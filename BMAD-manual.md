# Manual do BMAD Method — Guia para Iniciantes

> Este manual foi escrito para quem está começando a usar o BMAD Method e quer entender como o fluxo funciona na prática. Nada de jargão desnecessário — o objetivo é que você consiga usar a ferramenta de verdade depois de ler isso.

---

## O que é o BMAD Method?

**BMAD** significa **Build More Architect Dreams** (Construa Mais, Arquitete Sonhos). É um framework de desenvolvimento de software guiado por inteligência artificial que organiza todo o processo — desde a ideia inicial até o código funcionando em produção.

A grande diferença em relação a usar o ChatGPT ou o Claude diretamente é que o BMAD não pensa *por você*. Ele age como um time de especialistas (chamados de **Agentes**) que te guiam por um processo estruturado, extraindo o seu melhor raciocínio em colaboração com a IA.

**Em resumo:** você traz as ideias, o BMAD te ajuda a organizá-las e transformá-las em software real.

---

## Pré-requisitos

Antes de instalar, certifique-se de ter:

- **Node.js** versão 20 ou superior — [nodejs.org](https://nodejs.org)
- **Python** 3.10 ou superior — [python.org](https://www.python.org)
- **uv** (gerenciador de pacotes Python) — [docs.astral.sh/uv](https://docs.astral.sh/uv/)
- Uma **IDE com IA** — Claude Code, Cursor, Windsurf ou similar
- **Git** (recomendado para controle de versão)

---

## Instalação

Abra o terminal na pasta do seu projeto e execute:

```bash
npx bmad-method install
```

O instalador vai te perguntar:

1. **Onde instalar** — geralmente o diretório atual
2. **Qual IDE você usa** — Claude Code, Cursor, etc.
3. **Quais módulos instalar** — para a maioria dos casos, selecione **BMad Method (BMM)**

Após a instalação, duas pastas serão criadas:

```
seu-projeto/
├── _bmad/          # Agentes, workflows e configurações
├── _bmad-output/   # Aqui ficam os documentos gerados
└── .claude/skills/ # ou .cursor/skills/ — os "comandos" disponíveis
```

> **Dica:** Após instalar, abra sua IDE na pasta do projeto e execute `bmad-help`. Ele vai detectar o que já foi feito e te indicar o próximo passo.

---

## O Guia Principal: `bmad-help`

Antes de qualquer coisa, memorize este comando:

```
bmad-help
```

Você pode usar ele a qualquer momento para:

- Saber o que fazer em seguida
- Entender quais opções estão disponíveis
- Fazer perguntas em linguagem natural

**Exemplos de uso:**

```
bmad-help
bmad-help I have a SaaS idea, where do I start?
bmad-help I just finished the architecture, what do I do next?
bmad-help What are my options for UX design?
```

O `bmad-help` também **roda automaticamente ao final de cada workflow**, te dizendo exatamente qual é o próximo passo. Não precisa memorizar nada — ele guia você.

---

## As Três Rotas de Desenvolvimento

Dependendo do tamanho e complexidade do seu projeto, você escolhe uma das três rotas:

| Rota | Para que serve | Documentos gerados |
|---|---|---|
| **Quick Flow** | Correções de bugs, funcionalidades simples e bem definidas (1 a 15 stories) | Apenas uma tech-spec |
| **BMad Method** | Produtos, plataformas, funcionalidades complexas (10 a 50+ stories) | PRD + Arquitetura + UX |
| **Enterprise** | Sistemas com compliance, multi-tenant (30+ stories) | PRD + Arquitetura + Segurança + DevOps |

> Os números de stories são orientativos. Escolha pela necessidade de planejamento, não pela quantidade de tarefas.

---

## As 4 Fases do BMAD Method

O BMAD organiza o trabalho em quatro fases. Cada fase produz documentos que alimentam a próxima — assim os agentes de IA sempre sabem o contexto completo do que estão construindo.

```
Fase 1: Análise  →  Fase 2: Planejamento  →  Fase 3: Solucionamento  →  Fase 4: Implementação
(opcional)          (obrigatório)              (projetos complexos)       (construção)
```

---

### Fase 1: Análise (Opcional)

**Objetivo:** Explorar o espaço do problema e validar suas ideias antes de se comprometer com o planejamento.

Todos os workflows dessa fase são opcionais. Use quando você ainda está formando a visão do produto.

| Workflow | Para que serve | Produz |
|---|---|---|
| `bmad-brainstorming` | Sessão guiada de geração de ideias | `brainstorming-report.md` |
| `bmad-market-research` | Pesquisa de mercado e concorrentes | Relatório de pesquisa |
| `bmad-domain-research` | Pesquisa sobre o domínio do problema | Relatório de pesquisa |
| `bmad-technical-research` | Avaliação de viabilidade técnica | Relatório de pesquisa |
| `bmad-product-brief` | Documenta sua visão de produto | `product-brief.md` |
| `bmad-prfaq` | Método "Working Backwards" — pressiona o conceito | `prfaq-{projeto}.md` |

**Qual usar?**

| Situação | Ferramenta recomendada |
|---|---|
| Tenho uma ideia vaga, não sei por onde começar | `bmad-brainstorming` |
| Preciso entender o mercado antes de decidir | `bmad-market-research` |
| Já sei o que quero construir, só preciso documentar | `bmad-product-brief` |
| Quero garantir que a ideia vale a pena ser construída | `bmad-prfaq` |

---

### Fase 2: Planejamento (Obrigatório)

**Objetivo:** Definir *o que* construir e *para quem*.

Esta é a fase central. Todo projeto precisa passar por aqui.

**Para BMad Method e Enterprise:**

```
1. Abra um novo chat na sua IDE
2. Execute: bmad-create-prd
3. O agente PM (John) vai te guiar para criar o PRD
4. Resultado: PRD.md
```

**Para Quick Flow:**

```
1. Execute: bmad-quick-dev
2. Ele cuida de planejar E implementar em um único workflow
```

**UX Design (Opcional):**

Se o seu projeto tem interface visual e UX importa, após o PRD:

```
1. Execute: bmad-create-ux-design
2. Resultado: ux-spec.md
```

> **O que é PRD?** Product Requirements Document — o documento que define todos os requisitos do produto (funcionais e não-funcionais). É a "bíblia" do que será construído.

---

### Fase 3: Solucionamento (Para projetos BMad Method/Enterprise)

**Objetivo:** Decidir *como* construir e dividir o trabalho em stories.

Sem essa fase, agentes diferentes podem tomar decisões técnicas conflitantes (um usa REST API, outro usa GraphQL, e no final ninguém consegue integrar nada).

**Passo 1 — Criar a Arquitetura:**

```
1. Abra um novo chat
2. Execute: bmad-create-architecture
3. O agente Architect (Winston) vai guiar o processo
4. Resultado: architecture.md com decisões técnicas documentadas
```

**Passo 2 — Criar Épicos e Stories:**

```
1. Abra um novo chat
2. Execute: bmad-create-epics-and-stories
3. O agente PM (John) usa o PRD + Arquitetura para criar stories tecnicamente informadas
4. Resultado: arquivos de épico com stories
```

**Passo 3 — Verificar Prontidão (Altamente recomendado):**

```
1. Abra um novo chat
2. Execute: bmad-check-implementation-readiness
3. O Architect valida a coerência de todos os documentos de planejamento
4. Resultado: PASS / CONCERNS / FAIL
```

> **O que é uma Story?** É uma tarefa de desenvolvimento com contexto suficiente para um desenvolvedor (ou agente de IA) implementar de forma independente. Ex: "Como usuário, quero fazer login com e-mail e senha para acessar minha conta."

---

### Fase 4: Implementação (Construção)

**Objetivo:** Construir o projeto, uma story por vez.

**Passo 1 — Inicializar o Sprint:**

```
1. Execute: bmad-sprint-planning
2. Resultado: sprint-status.yaml (rastreia todos os épicos e stories)
```

**Passo 2 — Ciclo de Desenvolvimento (repita para cada story):**

```
1. Execute: bmad-create-story    → prepara a story para implementação
2. Execute: bmad-dev-story       → implementa a story (código + testes)
3. Execute: bmad-code-review     → valida a qualidade da implementação
```

**Outros workflows úteis na fase 4:**

| Workflow | Para que serve |
|---|---|
| `bmad-sprint-status` | Ver o progresso atual do sprint |
| `bmad-correct-course` | Lidar com mudanças significativas no meio do sprint |
| `bmad-retrospective` | Revisão após concluir um épico |
| `bmad-qa-generate-e2e-tests` | Gerar testes automatizados após concluir um épico |

> **Regra de ouro:** Sempre abra um **novo chat** para cada workflow. Reutilizar o mesmo chat pode causar conflitos de contexto.

---

## Quick Flow — A Rota Rápida

Para bugs, refatorações simples ou funcionalidades bem definidas, pule as fases 1 a 3 e use direto:

```
bmad-quick-dev
```

Você pode passar o contexto junto:

```
run quick-dev — Fix the login bug that allows empty passwords
run quick-dev — Refactor UserService to use async/await
```

O Quick Dev vai:
1. Entender sua intenção
2. Apresentar um plano para aprovação
3. Implementar a mudança
4. Fazer code review da própria implementação
5. Commitar localmente

Se algo sair errado, use `git revert HEAD` e tente novamente.

---

## Os Agentes (Especialistas de IA)

O BMAD tem agentes especializados, cada um com um papel definido. Você os invoca pelo nome:

| Agente | Skill ID | Especialidade |
|---|---|---|
| Mary (Analyst) | `bmad-analyst` | Brainstorming, pesquisa, product brief |
| John (Product Manager) | `bmad-pm` | Criação e validação de PRD, épicos, stories |
| Winston (Architect) | `bmad-architect` | Arquitetura de sistema |
| Amelia (Developer) | `bmad-agent-dev` | Implementação de código, code review |
| Sally (UX Designer) | `bmad-ux-designer` | Design de interface e experiência do usuário |
| Paige (Technical Writer) | `bmad-tech-writer` | Documentação técnica |

**Como invocar um agente:**

```
bmad-pm           → Invoca o PM (John)
bmad-architect    → Invoca o Arquiteto (Winston)
bmad-agent-dev    → Invoca a Desenvolvedora (Amelia)
```

Após invocar um agente, ele apresenta um menu de opções (chamadas de **triggers**). Por exemplo, após invocar `bmad-pm`:

- `CP` → Criar PRD
- `VP` → Validar PRD
- `EP` → Criar Épicos

---

## Party Mode — Múltiplos Agentes em Uma Conversa

Quer a perspectiva de vários especialistas ao mesmo tempo? Use o Party Mode:

```
bmad-party-mode
```

O BMad Master orquestra a conversa, selecionando os agentes mais relevantes para cada mensagem. Eles concordam, discordam e constroem sobre as ideias uns dos outros.

**Ótimo para:**
- Decisões técnicas importantes (monolit vs microsserviços?)
- Brainstormings amplos
- Post-mortems de problemas
- Retrospectivas e planejamento de sprint

---

## O Arquivo `project-context.md` — A "Constituição" do Projeto

Este arquivo opcional é um guia para os agentes de IA seguirem as convenções do *seu* projeto especificamente.

**Por que isso importa?** Sem ele, agentes diferentes podem tomar decisões inconsistentes entre si — um componente usa `async/await`, outro usa callbacks, um usa REST, outro usa GraphQL.

**Como criar:**

Opção 1 — Manualmente:
```bash
mkdir -p _bmad-output
touch _bmad-output/project-context.md
```

Opção 2 — Gerar automaticamente após a arquitetura:
```
bmad-generate-project-context
```

**O que colocar nele:**

```markdown
## Technology Stack & Versions

- Node.js 20.x, TypeScript 5.3, React 18.2
- State: Zustand (not Redux)
- Testing: Vitest, Playwright
- Styling: Tailwind CSS

## Critical Implementation Rules

**TypeScript:**
- Strict mode enabled — no `any` types
- Use `interface` for public APIs, `type` for unions

**Code Organization:**
- Components in `/src/components/` with co-located tests
- API calls use `apiClient` singleton — never fetch directly
```

Foque no que é **não-óbvio** — regras que os agentes poderiam ignorar ou errar por não conhecerem as convenções do seu time.

---

## Estrutura de Pastas Após o Processo Completo

```
seu-projeto/
├── _bmad/                          # Configuração do BMad (não edite)
├── _bmad-output/
│   ├── planning-artifacts/
│   │   ├── product-brief.md        # Fase 1 (opcional)
│   │   ├── PRD.md                  # Fase 2 — requisitos
│   │   ├── ux-spec.md              # Fase 2 (opcional)
│   │   ├── architecture.md         # Fase 3
│   │   └── epic-01.md              # Fase 3 — stories
│   ├── implementation-artifacts/
│   │   └── story-login.md          # Stories prontas para dev
│   └── project-context.md          # Regras do projeto
└── .claude/skills/                 # Skills instaladas
```

---

## Módulos Disponíveis

O BMAD pode ser expandido com módulos oficiais:

| Módulo | Código | Para que serve |
|---|---|---|
| **BMad Method** | `bmm` | Framework principal com 34+ workflows — instale sempre |
| **BMad Builder** | `bmb` | Crie seus próprios agentes e workflows customizados |
| **Test Architect** | `tea` | Estratégia de testes baseada em risco, automação avançada |
| **Game Dev Studio** | `gds` | Workflows para Unity, Unreal e Godot |
| **Creative Intelligence Suite** | `cis` | Brainstorming avançado, design thinking |

Para instalar módulos adicionais:

```bash
npx bmad-method install
```

---

## Fluxo Resumido — Colinha Rápida

### Novo projeto pequeno (Quick Flow)
```
1. npx bmad-method install
2. bmad-help
3. bmad-quick-dev  ← faz tudo em um comando
```

### Novo projeto médio/grande (BMad Method)
```
1. npx bmad-method install
2. bmad-help

--- Planejamento (novos chats para cada etapa) ---
3. bmad-brainstorming    (opcional)
4. bmad-product-brief    (opcional)
5. bmad-create-prd       ← obrigatório
6. bmad-create-ux-design (opcional, se tiver UI)

--- Solucionamento ---
7. bmad-create-architecture
8. bmad-create-epics-and-stories
9. bmad-check-implementation-readiness

--- Implementação (repita para cada story) ---
10. bmad-sprint-planning
11. bmad-create-story  →  bmad-dev-story  →  bmad-code-review
```

---

## Dicas Importantes para Quem Está Começando

**1. Sempre use novos chats**
Cada workflow deve rodar em um chat separado. Misturar contextos causa erros difíceis de diagnosticar.

**2. Não pule o `bmad-help`**
Ele analisa o estado atual do projeto e te diz exatamente o que fazer. Use antes de cada etapa se tiver dúvida.

**3. Revise os documentos gerados**
Os agentes produzem artefatos (PRD, arquitetura, stories), mas você precisa revisar e validar. O BMAD amplifica seu pensamento — não substitui ele.

**4. Comece com Quick Flow**
Se é seu primeiro projeto com BMAD, use `bmad-quick-dev` em algo pequeno para entender o fluxo antes de tentar o processo completo.

**5. O `project-context.md` faz diferença**
Especialmente em times ou projetos com convenções específicas, este arquivo garante consistência entre todos os agentes.

**6. Use o Party Mode para decisões difíceis**
Quando não souber qual caminho técnico tomar, `bmad-party-mode` traz múltiplas perspectivas ao mesmo tempo.

---

## Onde Pedir Ajuda

| Canal | Para que serve |
|---|---|
| **`bmad-help` (dentro da IDE)** | 80% das dúvidas do dia a dia |
| [Discord](https://discord.gg/gk8jAdXWmj) | Comunidade, perguntas em tempo real |
| [YouTube @BMadCode](https://youtube.com/@BMadCode) | Tutoriais em vídeo |
| [GitHub Issues](https://github.com/bmad-code-org/BMAD-METHOD/issues) | Bugs e feature requests |
| [Documentação oficial](https://docs.bmad-method.org) | Referência completa |

---

## Glossário Rápido

| Termo | Significado |
|---|---|
| **Agent / Agente** | Persona especializada de IA com expertise definida (PM, Arquiteto, Dev, etc.) |
| **Skill** | Comando que invoca um agente, workflow ou tarefa na sua IDE |
| **Workflow** | Processo guiado de múltiplos passos que produz um artefato |
| **PRD** | Product Requirements Document — lista de requisitos do produto |
| **Épico** | Conjunto de stories relacionadas que compõem uma funcionalidade maior |
| **Story** | Unidade de trabalho de desenvolvimento com contexto suficiente para implementação |
| **Trigger** | Código curto de menu de um agente (ex: `CP` para Create PRD dentro do PM agent) |
| **Quick Flow** | Rota simplificada que pula planejamento formal para trabalho pequeno e bem definido |
| **Party Mode** | Modo de múltiplos agentes colaborando em uma mesma conversa |
| **project-context.md** | Arquivo com regras e convenções do projeto para guiar os agentes de IA |
| **Sprint Status** | Arquivo YAML que rastreia o progresso de épicos e stories |

---

*Manual baseado no BMAD Method v6 — Para mais detalhes, consulte [docs.bmad-method.org](https://docs.bmad-method.org)*
