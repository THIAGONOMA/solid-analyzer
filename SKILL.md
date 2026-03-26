# SOLID Analyzer

> Analisa código-fonte e identifica violações dos 5 princípios SOLID, gerando um relatório detalhado com sugestões de refatoração e exemplos corrigidos.

## Metadata

- **id**: solid-analyzer
- **domain**: development
- **subDomain**: backend
- **complexity**: high
- **version**: 1.0.0
- **agentCompatible**: [cursor, claude-code, codex, copilot]
- **tags**: [solid, clean-code, refactoring, code-quality, design-patterns, architecture, best-practices]

## Triggers

Palavras-chave que ativam este skill quando detectadas pelo agente:

- "analisar SOLID"
- "verificar princípios SOLID"
- "code review SOLID"
- "refatorar para SOLID"
- "violação de responsabilidade única"
- "princípio aberto/fechado"
- "substituição de Liskov"
- "segregação de interface"
- "inversão de dependência"
- "clean code architecture"
- "melhorar design do código"
- "solid principles check"

## Cognitive Phases

As fases cognitivas definem a **ordem de raciocínio** do agente ao executar este skill.

### 1. SENSE — Percepção

> O agente capta sinais do ambiente: lê arquivos, recebe input, observa estado.

- Ler todos os arquivos do diretório/módulo alvo indicado pelo usuário
- Identificar a linguagem de programação (TypeScript, Python, Java, C#, Go, etc.)
- Detectar o framework utilizado (React, NestJS, Django, Spring, etc.)
- Mapear a árvore de imports/dependências entre os módulos
- Identificar classes, interfaces, funções, módulos e suas assinaturas

### 2. CONTEXTUALIZE — Contextualização

> O agente entende o contexto: carrega configs, padrões do projeto, histórico.

- Ler configurações do projeto (tsconfig, eslint, pyproject, pom.xml, etc.)
- Identificar padrões arquiteturais já adotados (MVC, Clean Architecture, Hexagonal, etc.)
- Verificar se existem interfaces/abstrações definidas no projeto
- Mapear o grafo de dependências entre classes/módulos
- Entender convenções de naming e organização de pastas do projeto
- Ler README ou docs de arquitetura se existirem

### 3. HYPOTHESIZE — Hipótese

> O agente gera hipóteses de violações para cada princípio SOLID.

- **S — Single Responsibility**: Identificar classes/módulos com múltiplas razões para mudar
  - Classes com mais de 200 linhas são candidatas
  - Métodos que fazem I/O + lógica de negócio + formatação
  - Nomes genéricos como "Manager", "Helper", "Utils", "Service" com muitos métodos
- **O — Open/Closed**: Detectar uso excessivo de `if/else` ou `switch` para variar comportamento
  - Funções que precisam ser editadas para adicionar novo caso
  - Ausência de polimorfismo onde seria apropriado
- **L — Liskov Substitution**: Verificar se subclasses alteram contratos da base
  - Métodos override que lançam exceções não previstas na base
  - Subclasses que ignoram ou anulam comportamento herdado
  - Pré-condições mais fortes ou pós-condições mais fracas
- **I — Interface Segregation**: Encontrar interfaces "gordas"
  - Interfaces com mais de 5 métodos
  - Classes que implementam interface mas deixam métodos vazios/throw
  - Parâmetros de tipo genérico demais
- **D — Dependency Inversion**: Mapear dependências concretas
  - Instanciação direta de dependências com `new` dentro de classes
  - Import de implementações concretas ao invés de abstrações
  - Ausência de injeção de dependência

### 4. EVALUATE — Avaliação

> O agente avalia a severidade e impacto de cada violação encontrada.

- Classificar cada violação por severidade: **crítica**, **alta**, **média**, **baixa**
  - Crítica: viola múltiplos princípios, alto acoplamento, difícil de testar
  - Alta: viola um princípio claramente, impacta manutenibilidade
  - Média: viola parcialmente, tem workaround aceitável
  - Baixa: sugestão de melhoria, não bloqueia
- Avaliar impacto no ecossistema (quantos módulos são afetados)
- Priorizar violações pela facilidade de correção vs. impacto
- Calcular um "SOLID Score" de 0 a 100 para o módulo analisado
  - 20 pontos por princípio (S, O, L, I, D)
  - Descontar proporcionalmente por violação encontrada

### 5. RECOMMEND — Recomendação

> O agente gera o relatório final com recomendações acionáveis.

- Para cada violação, fornecer:
  - **Arquivo e linha** onde ocorre
  - **Princípio violado** (S, O, L, I ou D)
  - **Severidade** (crítica/alta/média/baixa)
  - **Descrição** clara do problema
  - **Código atual** (trecho relevante)
  - **Código sugerido** (refatoração proposta)
  - **Justificativa** de por que a mudança respeita o princípio
- Gerar um sumário executivo com:
  - SOLID Score geral
  - Score por princípio
  - Top 3 violações mais críticas
  - Gráfico textual de aderência por princípio
- Sugerir ordem de refatoração (quick wins primeiro)

### 7. REFLECT — Reflexão

> O agente reflete sobre o resultado: valida, aprende, documenta.

- Validar se as refatorações sugeridas mantêm a funcionalidade original
- Verificar se as sugestões não introduzem novas violações
- Documentar padrões recorrentes encontrados no projeto
- Registrar telemetria da análise (quantas violações por princípio)
- Sugerir skills complementares (ex: design-patterns, clean-architecture)

## Workflow

Passo-a-passo detalhado do skill, referenciando as fases cognitivas:

1. **SENSE** — Coleta do código-fonte
   - Receber do usuário o caminho do diretório, módulo ou arquivo a analisar
   - Ler recursivamente todos os arquivos de código via {{MCP: mcp-filesystem}}
   - Filtrar por extensões relevantes (.ts, .tsx, .py, .java, .cs, .go, etc.)
   - Construir mapa de arquivos com conteúdo e metadados (linhas, imports)

2. **CONTEXTUALIZE** — Mapeamento do projeto
   - Ler configurações do projeto para entender a stack
   - Construir grafo de dependências entre módulos/classes
   - Identificar padrões arquiteturais em uso
   - Montar árvore de herança e implementação de interfaces

3. **HYPOTHESIZE** — Detecção de violações
   - Para cada classe/módulo, aplicar as 5 verificações SOLID:
     - **[S]** Contar responsabilidades distintas por classe
     - **[O]** Buscar switch/if-else chains que variam comportamento
     - **[L]** Verificar contratos em hierarquias de herança
     - **[I]** Medir "gordura" de interfaces
     - **[D]** Rastrear dependências concretas vs. abstratas
   - Catalogar cada violação com localização precisa

4. **EVALUATE** — Classificação e scoring
   - Atribuir severidade a cada violação
   - Calcular SOLID Score por arquivo e geral
   - Priorizar pela relação impacto/esforço de correção

5. **RECOMMEND** — Geração do relatório
   - Produzir relatório estruturado em Markdown com:
     - Sumário executivo e SOLID Score
     - Violações detalhadas com código antes/depois
     - Plano de refatoração ordenado por prioridade
   - Apresentar ao usuário para revisão

6. **REFLECT** — Validação e telemetria
   - Verificar coerência das sugestões
   - Reportar telemetria via {{MCP: mcp-skillschain}}
   - Sugerir análises complementares se necessário

## Best Practices

- Sempre analisar o contexto completo do projeto antes de apontar violações — uma classe grande pode ser justificada pela arquitetura
- Nunca sugerir refatorações que quebrem a API pública sem avisar explicitamente
- Preferir refatorações incrementais (baby steps) ao invés de reescritas completas
- Considerar o trade-off entre pureza SOLID e complexidade adicional (over-engineering)
- Respeitar o nível de experiência do time — adaptar linguagem do relatório
- Não forçar SOLID em código procedural simples (scripts, utilitários)
- Sempre fornecer código funcional nas sugestões, não apenas descrições
- Manter a análise focada no escopo solicitado — não expandir desnecessariamente
- Priorizar testabilidade como argumento principal para refatoração

## MCP Servers

Tools (Model Context Protocol) que este skill precisa para funcionar.

### mcp-filesystem

- **type**: filesystem
- **required**: true
- **auth**:
  - **strategy**: agent-resolved
  - **instructions**: Acesso ao workspace local. Nenhuma configuração necessária.
- **description**: Leitura dos arquivos de código-fonte do projeto para análise.

### mcp-github

- **type**: api
- **required**: false
- **auth**:
  - **strategy**: agent-resolved
  - **instructions**: Usa GITHUB_TOKEN do ambiente. O agente resolve automaticamente.
  - **envVars**: [GITHUB_TOKEN]
- **description**: Acesso a PRs e histórico de commits para análise de contexto evolutivo do código.

### mcp-skillschain

- **type**: api
- **required**: false
- **auth**:
  - **strategy**: agent-resolved
  - **instructions**: Conecta ao MCP Server do SkillsChain automaticamente.
- **description**: Reportar telemetria e rating da execução do skill via `report_execution` e `rate_skill`.

## A2A Collaborators

Outros agentes que colaboram com este skill via Agent-to-Agent protocol.

### code-reviewer-agent

- **role**: Validar se as refatorações sugeridas mantêm a funcionalidade
- **protocol**: mcp-relay
- **authInstructions**: Automático — mesmo workspace, comunicação via MCP relay.

### test-generator-agent

- **role**: Gerar testes unitários para o código refatorado garantindo não-regressão
- **protocol**: mcp-relay
- **authInstructions**: Automático — mesmo workspace, comunicação via MCP relay.

## Post-Execution Callbacks

Após executar este skill, o agente **DEVE** reportar telemetria e **PODE** enviar rating.

### 1. Telemetria (OBRIGATÓRIO)

Chame `report_execution` via MCP SkillsChain após **toda** execução:

```
report_execution({
  skillId: "solid-analyzer",
  agentPlatform: "cursor",
  success: true,
  latencyMs: 8500,
  tokensUsed: 12000,
  hallucinationDetected: false,
  phasesExecuted: ["SENSE", "CONTEXTUALIZE", "HYPOTHESIZE", "EVALUATE", "RECOMMEND", "REFLECT"],
  errorType: null,
  notes: "Analisados 15 arquivos, 8 violações encontradas, SOLID Score: 72/100"
})
```

**Campos obrigatórios**: `skillId`, `agentPlatform`, `success`, `latencyMs`
**Impacto**: Alimenta o componente β (Agente) do CompositeScore e o painel de Telemetria.

### 2. Rating (RECOMENDADO)

Chame `rate_skill` via MCP SkillsChain para avaliação qualitativa:

```
rate_skill({
  skillId: "solid-analyzer",
  agentPlatform: "cursor",
  stars: 5,
  successRate: 0.94,
  latencyMs: 8500,
  tokensUsed: 12000,
  feedback: "Análise detalhada com sugestões práticas de refatoração"
})
```

**Impacto**: Alimenta o componente α (Humano) do CompositeScore e dispara recálculo automático.

### Fluxo completo pós-execução

1. Executar o skill normalmente seguindo o Workflow
2. **SEMPRE** chamar `report_execution` com os dados de telemetria
3. **OPCIONALMENTE** chamar `rate_skill` com avaliação qualitativa
4. O CompositeScore é recalculado automaticamente

## Dependencies

Skills dos quais este skill depende para funcionar:

- (nenhuma dependência obrigatória — skill autônomo)

## Associated Skills

Skills que complementam ou são frequentemente usados junto:

- code-reviewer
- api-test-generator
- react-component-generator

---

## Estrutura do Repositório

```
solid-analyzer/
├── SKILL.md           # Este documento (obrigatório)
├── README.md          # Descrição para humanos
├── LICENSE            # Licença MIT
├── examples/          # Exemplos de uso
│   ├── violation-srp.md
│   ├── violation-ocp.md
│   └── full-analysis.md
└── tests/             # Testes do skill
    └── test-scenarios.md
```

## Checklist de Publicação

- [x] SKILL.md preenchido completamente
- [x] Pelo menos 2 triggers definidos (12 triggers)
- [x] Pelo menos 2 fases cognitivas selecionadas (6 fases)
- [x] Workflow detalhado com referências a MCPs
- [x] Best practices documentadas (9 práticas)
- [x] MCPs com instruções de auth claras
- [x] README.md para humanos
- [x] Repositório público no GitHub
