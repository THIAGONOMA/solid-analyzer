# Exemplo: Relatório Completo de Análise SOLID

## SOLID Analysis Report

**Projeto**: e-commerce-api  
**Escopo**: `src/services/`  
**Arquivos analisados**: 12  
**Data**: 2026-03-25  

---

## SOLID Score: 62/100

```
S — Single Responsibility   ████████░░░░░░░░░░░░ 10/20  (3 violações)
O — Open/Closed             ████████████░░░░░░░░ 14/20  (1 violação)
L — Liskov Substitution     ████████████████████ 20/20  (0 violações)
I — Interface Segregation   ██████░░░░░░░░░░░░░░  8/20  (3 violações)
D — Dependency Inversion    ████████░░░░░░░░░░░░ 10/20  (4 violações)
                            ─────────────────────
                            TOTAL: 62/100
```

---

## Sumário Executivo

| Severidade | Quantidade |
|------------|------------|
| 🔴 Crítica | 2 |
| 🟠 Alta | 4 |
| 🟡 Média | 3 |
| 🔵 Baixa | 2 |
| **Total** | **11** |

### Top 3 Violações Críticas

1. **`OrderService.ts`** — God class com 450 linhas e 8 responsabilidades (SRP + DIP)
2. **`IRepository.ts`** — Interface com 15 métodos, apenas 4 usados por cada implementação (ISP)
3. **`NotificationService.ts`** — Switch com 6 canais, precisa editar para adicionar novo (OCP)

---

## Violações Detalhadas

### 🔴 [CRÍTICA] #1 — SRP — OrderService.ts

**Arquivo**: `src/services/OrderService.ts`  
**Linhas**: 1-450  
**Responsabilidades misturadas**: validação, persistência, pagamento, notificação, inventário, auditoria, cálculo de frete, geração de nota fiscal

**Código atual** (resumido):
```typescript
class OrderService {
  async createOrder(dto: CreateOrderDto) {
    // Valida dados (responsabilidade 1)
    this.validateOrder(dto);
    // Calcula frete (responsabilidade 2)
    const shipping = this.calculateShipping(dto.address, dto.items);
    // Processa pagamento (responsabilidade 3)
    const payment = await this.processPayment(dto.paymentMethod, total);
    // Salva no banco (responsabilidade 4)
    const order = await this.db.orders.create({ ...dto, shipping, payment });
    // Atualiza estoque (responsabilidade 5)
    await this.updateInventory(dto.items);
    // Envia email (responsabilidade 6)
    await this.sendConfirmationEmail(order);
    // Gera nota fiscal (responsabilidade 7)
    await this.generateInvoice(order);
    // Log de auditoria (responsabilidade 8)
    await this.logAudit("ORDER_CREATED", order.id);
    return order;
  }
  // + 20 métodos privados auxiliares...
}
```

**Refatoração sugerida**: Decompor em `OrderValidator`, `ShippingCalculator`, `PaymentFacade`, `OrderRepository`, `InventoryService`, `OrderNotifier`, `InvoiceGenerator`, `AuditLogger` + `CreateOrderUseCase` como orquestrador.

**Esforço estimado**: Alto (4-6h)  
**Impacto**: Muito alto — desbloqueia testabilidade de toda a camada de pedidos

---

### 🔴 [CRÍTICA] #2 — ISP — IRepository.ts

**Arquivo**: `src/interfaces/IRepository.ts`  
**Linha**: 1-35

**Código atual**:
```typescript
interface IRepository<T> {
  findById(id: string): Promise<T | null>;
  findAll(): Promise<T[]>;
  findByFilter(filter: Partial<T>): Promise<T[]>;
  create(data: Partial<T>): Promise<T>;
  update(id: string, data: Partial<T>): Promise<T>;
  delete(id: string): Promise<void>;
  softDelete(id: string): Promise<void>;
  restore(id: string): Promise<void>;
  count(): Promise<number>;
  exists(id: string): Promise<boolean>;
  bulkCreate(data: Partial<T>[]): Promise<T[]>;
  bulkDelete(ids: string[]): Promise<void>;
  findWithPagination(page: number, limit: number): Promise<{ data: T[]; total: number }>;
  aggregate(pipeline: any): Promise<any>;
  rawQuery(sql: string): Promise<any>;
}
```

**Problema**: `AuditLogRepository` implementa essa interface mas joga `NotImplementedError` em 8 dos 15 métodos.

**Refatoração sugerida**:
```typescript
interface IReadRepository<T> {
  findById(id: string): Promise<T | null>;
  findAll(): Promise<T[]>;
  exists(id: string): Promise<boolean>;
}

interface IWriteRepository<T> {
  create(data: Partial<T>): Promise<T>;
  update(id: string, data: Partial<T>): Promise<T>;
  delete(id: string): Promise<void>;
}

interface IBulkRepository<T> {
  bulkCreate(data: Partial<T>[]): Promise<T[]>;
  bulkDelete(ids: string[]): Promise<void>;
}

interface IPaginatedRepository<T> {
  findWithPagination(page: number, limit: number): Promise<{ data: T[]; total: number }>;
}
```

**Esforço estimado**: Médio (2-3h)  
**Impacto**: Alto — elimina dead code e simplifica implementações

---

### 🟠 [ALTA] #3 — DIP — ProductService.ts:8

**Arquivo**: `src/services/ProductService.ts`  
**Linha**: 8

```typescript
// ❌ Dependência concreta instanciada internamente
class ProductService {
  private cache = new RedisCache("localhost:6379"); // Acoplamento direto
  private db = new PostgresPool("postgres://...");  // Acoplamento direto

  async getProduct(id: string) {
    const cached = await this.cache.get(`product:${id}`);
    if (cached) return JSON.parse(cached);
    const product = await this.db.query("SELECT * FROM products WHERE id = $1", [id]);
    await this.cache.set(`product:${id}`, JSON.stringify(product), 3600);
    return product;
  }
}
```

**Refatoração sugerida**:
```typescript
// ✅ Depende de abstrações
interface CachePort {
  get(key: string): Promise<string | null>;
  set(key: string, value: string, ttlSeconds: number): Promise<void>;
}

interface ProductRepository {
  findById(id: string): Promise<Product | null>;
}

class ProductService {
  constructor(
    private readonly cache: CachePort,
    private readonly repo: ProductRepository,
  ) {}

  async getProduct(id: string): Promise<Product | null> {
    const cached = await this.cache.get(`product:${id}`);
    if (cached) return JSON.parse(cached);
    const product = await this.repo.findById(id);
    if (product) await this.cache.set(`product:${id}`, JSON.stringify(product), 3600);
    return product;
  }
}
```

**Esforço estimado**: Baixo (1h)  
**Impacto**: Alto — permite trocar Redis/Postgres e testar com mocks

---

## Plano de Refatoração (Quick Wins First)

| # | Violação | Esforço | Impacto | Prioridade |
|---|----------|---------|---------|------------|
| 1 | DIP — ProductService.ts | 🟢 Baixo | 🔴 Alto | ⭐⭐⭐⭐⭐ |
| 2 | DIP — UserService.ts | 🟢 Baixo | 🔴 Alto | ⭐⭐⭐⭐⭐ |
| 3 | DIP — EmailService.ts | 🟢 Baixo | 🟠 Médio | ⭐⭐⭐⭐ |
| 4 | DIP — CacheService.ts | 🟢 Baixo | 🟠 Médio | ⭐⭐⭐⭐ |
| 5 | ISP — IRepository.ts | 🟡 Médio | 🔴 Alto | ⭐⭐⭐⭐ |
| 6 | OCP — NotificationService.ts | 🟡 Médio | 🟠 Médio | ⭐⭐⭐ |
| 7 | SRP — OrderService.ts | 🔴 Alto | 🔴 Muito alto | ⭐⭐⭐ |
| 8-11 | Violações menores | 🟢-🟡 | 🔵-🟡 | ⭐⭐ |

**Recomendação**: Começar pelos itens 1-4 (DIP) — são quick wins que desbloqueiam testabilidade imediata sem grandes mudanças estruturais.
