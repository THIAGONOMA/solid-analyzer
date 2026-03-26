# Exemplo: Violação do OCP (Open/Closed Principle)

## Código com Violação

```typescript
// ❌ PaymentProcessor.ts — Precisa ser editado para adicionar novo método de pagamento
export class PaymentProcessor {
  async processPayment(method: string, amount: number, data: any): Promise<PaymentResult> {
    if (method === "credit_card") {
      const gateway = new StripeGateway();
      return gateway.charge(data.cardToken, amount);
    } else if (method === "pix") {
      const pix = new PixService();
      return pix.generateQRCode(data.pixKey, amount);
    } else if (method === "boleto") {
      const boleto = new BoletoService();
      return boleto.generate(data.cpf, amount, data.dueDate);
    } else if (method === "paypal") {
      const paypal = new PayPalClient();
      return paypal.createOrder(data.email, amount);
    } else {
      throw new Error(`Método de pagamento não suportado: ${method}`);
    }
  }

  async refund(method: string, transactionId: string): Promise<void> {
    if (method === "credit_card") {
      // ... refund via Stripe
    } else if (method === "pix") {
      // ... refund via Pix
    } else if (method === "boleto") {
      // ... não suporta refund direto
      throw new Error("Boleto não suporta refund automático");
    }
    // Cada novo método = mais um else-if aqui também
  }
}
```

## Análise

**Princípio violado**: O — Open/Closed  
**Severidade**: 🟠 Alta  
**Arquivo**: `PaymentProcessor.ts`

### Problemas:
1. Para adicionar "Apple Pay", precisa **modificar** `processPayment` e `refund`
2. Chain de `if/else` cresce linearmente com cada novo método
3. Instanciação direta de dependências concretas (viola DIP também)
4. Alto risco de regressão — tocar neste arquivo pode quebrar métodos existentes

## Refatoração Sugerida

```typescript
// ✅ Aberto para extensão, fechado para modificação

interface PaymentStrategy {
  readonly method: string;
  charge(amount: number, data: Record<string, unknown>): Promise<PaymentResult>;
  refund(transactionId: string): Promise<void>;
  supportsRefund(): boolean;
}

class CreditCardPayment implements PaymentStrategy {
  readonly method = "credit_card";
  constructor(private readonly gateway: StripeGateway) {}

  async charge(amount: number, data: Record<string, unknown>): Promise<PaymentResult> {
    return this.gateway.charge(data.cardToken as string, amount);
  }

  async refund(transactionId: string): Promise<void> {
    await this.gateway.refund(transactionId);
  }

  supportsRefund(): boolean { return true; }
}

class PixPayment implements PaymentStrategy {
  readonly method = "pix";
  constructor(private readonly service: PixService) {}

  async charge(amount: number, data: Record<string, unknown>): Promise<PaymentResult> {
    return this.service.generateQRCode(data.pixKey as string, amount);
  }

  async refund(transactionId: string): Promise<void> {
    await this.service.reverseTransfer(transactionId);
  }

  supportsRefund(): boolean { return true; }
}

// Adicionar Apple Pay = criar nova classe, ZERO modificação no existente
class ApplePayPayment implements PaymentStrategy {
  readonly method = "apple_pay";
  constructor(private readonly client: ApplePayClient) {}
  async charge(amount: number, data: Record<string, unknown>): Promise<PaymentResult> { /* ... */ }
  async refund(transactionId: string): Promise<void> { /* ... */ }
  supportsRefund(): boolean { return true; }
}

// Processor não precisa mudar nunca
export class PaymentProcessor {
  private readonly strategies: Map<string, PaymentStrategy>;

  constructor(strategies: PaymentStrategy[]) {
    this.strategies = new Map(strategies.map(s => [s.method, s]));
  }

  async processPayment(method: string, amount: number, data: Record<string, unknown>): Promise<PaymentResult> {
    const strategy = this.strategies.get(method);
    if (!strategy) throw new Error(`Método não suportado: ${method}`);
    return strategy.charge(amount, data);
  }

  async refund(method: string, transactionId: string): Promise<void> {
    const strategy = this.strategies.get(method);
    if (!strategy) throw new Error(`Método não encontrado: ${method}`);
    if (!strategy.supportsRefund()) throw new Error(`${method} não suporta refund`);
    await strategy.refund(transactionId);
  }
}
```

### Por que respeita o OCP:
- `PaymentProcessor` **nunca precisa ser modificado** para suportar novos métodos
- Basta criar uma nova classe que implementa `PaymentStrategy`
- Registrar a nova strategy na composição (DI container ou factory)
- Zero risco de regressão nos métodos existentes
