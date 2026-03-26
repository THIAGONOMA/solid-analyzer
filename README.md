# 🏗️ SOLID Analyzer — SkillsChain Skill

**Analisa código-fonte e identifica violações dos 5 princípios SOLID com sugestões de refatoração.**

[![SkillsChain Compatible](https://img.shields.io/badge/SkillsChain-v1.0-818cf8)](https://github.com/THIAGONOMA/skillschain)
[![SOLID Score](https://img.shields.io/badge/SOLID-5%20princípios-34d399)](.)
[![Platforms](https://img.shields.io/badge/Cursor%20%7C%20Claude%20%7C%20Codex%20%7C%20Copilot-compatible-38bdf8)](.)

---

## O que faz?

Este skill instrui agentes IA a analisarem código-fonte e identificarem violações dos princípios SOLID:

| Princípio | Verificação |
|-----------|-------------|
| **S** — Single Responsibility | Classes com múltiplas razões para mudar |
| **O** — Open/Closed | `if/else`/`switch` chains ao invés de polimorfismo |
| **L** — Liskov Substitution | Subclasses que quebram contratos da base |
| **I** — Interface Segregation | Interfaces "gordas" com métodos não utilizados |
| **D** — Dependency Inversion | Dependências concretas ao invés de abstrações |

## Output

O skill gera um **relatório estruturado** contendo:

- **SOLID Score** (0-100) — geral e por princípio
- **Violações detalhadas** com arquivo, linha, severidade e código
- **Sugestões de refatoração** com código antes/depois
- **Plano de ação** ordenado por impacto/esforço

## Linguagens Suportadas

TypeScript, JavaScript, Python, Java, C#, Go, Kotlin, Ruby, PHP, Rust

## Como Usar

### 1. Com Cursor (`.mdc`)

Baixe o skill via MCP SkillsChain ou copie o `SKILL.md` para `.cursor/rules/`:

```bash
# Via MCP
search_skills({ query: "solid analyzer" })
download_skill({ skillId: "solid-analyzer", platform: "cursor" })
```

Depois basta pedir ao agente:

> "Analise o diretório src/services/ aplicando os princípios SOLID"

### 2. Com Claude Code

Copie o `SKILL.md` para `CLAUDE.md` na raiz do projeto ou baixe via MCP:

```bash
download_skill({ skillId: "solid-analyzer", platform: "claude-code" })
```

### 3. Com Codex / Copilot

Copie para `AGENTS.md` ou use o template correspondente.

## Fases Cognitivas

O skill utiliza **6 das 7 fases cognitivas** do SkillsChain:

```
SENSE → CONTEXTUALIZE → HYPOTHESIZE → EVALUATE → RECOMMEND → REFLECT
  📡         🔍              💡           ⚖️          📋         🪞
Lê código  Mapeia deps   Detecta      Classifica   Gera       Valida
                         violações    severidade   relatório  resultado
```

## Conexões MCP

| MCP Server | Tipo | Obrigatório | Uso |
|------------|------|-------------|-----|
| `mcp-filesystem` | filesystem | ✅ | Leitura dos arquivos de código |
| `mcp-github` | api | ❌ | Contexto de PRs e commits |
| `mcp-skillschain` | api | ❌ | Telemetria e rating |

## Exemplo de Relatório

```markdown
# SOLID Analysis Report

## Score: 68/100

| Princípio | Score | Violações |
|-----------|-------|-----------|
| S — Single Responsibility  | 12/20 | 3 |
| O — Open/Closed            | 16/20 | 1 |
| L — Liskov Substitution    | 20/20 | 0 |
| I — Interface Segregation  | 10/20 | 2 |
| D — Dependency Inversion   | 10/20 | 4 |

## Top Violações

### 🔴 [CRÍTICA] SRP — UserService.ts:15
UserService tem 340 linhas e gerencia autenticação, 
perfil, notificações e permissões.

**Antes:**  class UserService { authenticate()... updateProfile()... sendNotification()... }
**Depois:** AuthService, ProfileService, NotificationService (separados)
```

## Licença

MIT — use livremente em qualquer projeto.
