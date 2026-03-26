# Cenários de Teste — SOLID Analyzer

## Cenário 1: Código limpo (sem violações)

**Input**: Projeto com classes pequenas, interfaces segregadas, DI container configurado.

**Expected Output**:
- SOLID Score: 95-100/100
- 0 violações críticas ou altas
- Possíveis sugestões de baixa severidade

**Validação**: O skill deve reconhecer código bem estruturado e não forçar refatorações desnecessárias.

---

## Cenário 2: God Class clássica

**Input**: Classe `AppManager` com 800+ linhas contendo lógica de auth, DB, email, cache, logging.

**Expected Output**:
- Violação SRP (crítica)
- Violação DIP (alta) — instanciações diretas
- Sugestão de decomposição em 5+ classes
- SOLID Score: < 40/100

---

## Cenário 3: Switch/case extensivo

**Input**: Função com 10+ cases para processar diferentes tipos de evento.

**Expected Output**:
- Violação OCP (alta)
- Sugestão de Strategy Pattern ou polimorfismo
- Código refatorado com interface + implementações

---

## Cenário 4: Interface gorda

**Input**: Interface `IService` com 20 métodos, 3 implementações que usam apenas 5-8 cada.

**Expected Output**:
- Violação ISP (alta)
- Sugestão de split em 3-4 interfaces menores
- Mapeamento de quais implementações usam quais grupos

---

## Cenário 5: Violação de Liskov

**Input**: Classe base `Bird` com `fly()`, subclasse `Penguin` que lança exceção em `fly()`.

**Expected Output**:
- Violação LSP (alta)
- Sugestão de reestruturar hierarquia com `FlyingBird` e `NonFlyingBird`

---

## Cenário 6: Linguagem Python

**Input**: Projeto Django com models, views e serializers.

**Expected Output**:
- Análise adaptada para padrões Python/Django
- Reconhecer que models Django têm convenções próprias
- Foco em services/views que violam SOLID

---

## Cenário 7: Escopo parcial

**Input**: Usuário pede análise apenas do princípio "D" (Dependency Inversion).

**Expected Output**:
- Relatório focado apenas em DIP
- Score parcial (0-20 para DIP)
- Não reportar violações de outros princípios
