# Exemplo: Violação do SRP (Single Responsibility Principle)

## Código com Violação

```typescript
// ❌ UserService.ts — Classe com múltiplas responsabilidades
export class UserService {
  private db: Database;
  private mailer: SmtpClient;
  private logger: Logger;

  constructor() {
    this.db = new Database("postgres://...");
    this.mailer = new SmtpClient("smtp://...");
    this.logger = new Logger("user-service");
  }

  async createUser(data: CreateUserDto): Promise<User> {
    const hashedPassword = await bcrypt.hash(data.password, 10);
    const user = await this.db.query(
      "INSERT INTO users (name, email, password) VALUES ($1, $2, $3) RETURNING *",
      [data.name, data.email, hashedPassword]
    );
    
    await this.mailer.send({
      to: data.email,
      subject: "Bem-vindo!",
      html: `<h1>Olá ${data.name}</h1><p>Sua conta foi criada.</p>`,
    });

    this.logger.info(`User created: ${user.id}`);

    await this.db.query(
      "INSERT INTO audit_log (action, entity, entity_id) VALUES ($1, $2, $3)",
      ["CREATE", "user", user.id]
    );

    return user;
  }

  async updateProfile(userId: string, data: UpdateProfileDto): Promise<User> {
    // ... atualiza perfil, envia email de confirmação, loga auditoria
  }

  async deleteUser(userId: string): Promise<void> {
    // ... deleta usuário, envia email, limpa dados, loga
  }

  async resetPassword(email: string): Promise<void> {
    // ... gera token, envia email, loga
  }

  generateReport(startDate: Date, endDate: Date): string {
    // ... gera relatório CSV de usuários — responsabilidade completamente diferente
  }
}
```

## Análise

**Princípio violado**: S — Single Responsibility  
**Severidade**: 🔴 Crítica  
**Arquivo**: `UserService.ts`

### Responsabilidades misturadas:
1. **Persistência** — queries SQL diretas
2. **Autenticação** — hash de password
3. **Notificação** — envio de emails
4. **Auditoria** — log de ações
5. **Relatório** — geração de CSV

A classe tem **5 razões diferentes para mudar**.

## Refatoração Sugerida

```typescript
// ✅ Separação em serviços com responsabilidade única

export class UserRepository {
  constructor(private readonly db: Database) {}

  async create(data: { name: string; email: string; password: string }): Promise<User> {
    return this.db.query(
      "INSERT INTO users (name, email, password) VALUES ($1, $2, $3) RETURNING *",
      [data.name, data.email, data.password]
    );
  }

  async findById(id: string): Promise<User | null> { /* ... */ }
  async update(id: string, data: Partial<User>): Promise<User> { /* ... */ }
  async delete(id: string): Promise<void> { /* ... */ }
}

export class PasswordService {
  async hash(plain: string): Promise<string> {
    return bcrypt.hash(plain, 10);
  }
}

export class UserNotifier {
  constructor(private readonly mailer: SmtpClient) {}

  async sendWelcome(user: User): Promise<void> {
    await this.mailer.send({
      to: user.email,
      subject: "Bem-vindo!",
      html: `<h1>Olá ${user.name}</h1><p>Sua conta foi criada.</p>`,
    });
  }
}

export class AuditLogger {
  constructor(private readonly db: Database) {}

  async log(action: string, entity: string, entityId: string): Promise<void> {
    await this.db.query(
      "INSERT INTO audit_log (action, entity, entity_id) VALUES ($1, $2, $3)",
      [action, entity, entityId]
    );
  }
}

export class CreateUserUseCase {
  constructor(
    private readonly userRepo: UserRepository,
    private readonly passwordService: PasswordService,
    private readonly notifier: UserNotifier,
    private readonly audit: AuditLogger,
  ) {}

  async execute(data: CreateUserDto): Promise<User> {
    const hashedPassword = await this.passwordService.hash(data.password);
    const user = await this.userRepo.create({ ...data, password: hashedPassword });
    await this.notifier.sendWelcome(user);
    await this.audit.log("CREATE", "user", user.id);
    return user;
  }
}
```

### Por que respeita o SRP:
- Cada classe tem **exatamente uma razão para mudar**
- `UserRepository` muda só se o schema mudar
- `PasswordService` muda só se a estratégia de hash mudar
- `UserNotifier` muda só se o template de email mudar
- `AuditLogger` muda só se o formato de auditoria mudar
- `CreateUserUseCase` orquestra — muda só se o fluxo de criação mudar
