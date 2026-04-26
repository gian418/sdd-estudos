# Manual de uso do GSD (Get Shit Done)

> Este manual foi escrito para profissionais **Junior** que estão começando a trabalhar com o fluxo GSD. O objetivo é explicar o que é o sistema, como ele funciona e como utilizá-lo no dia a dia, sem complicar demais.

---

## O que é o GSD?

GSD significa **Get Shit Done** — ou seja, "fazer as coisas acontecerem". É um sistema que organiza e potencializa o uso de ferramentas de IA (como Claude Code, OpenCode, Cursor, entre outras) para desenvolver software de forma **confiável e consistente**.

### Qual problema ele resolve?

Quando você usa IA para gerar código sem estrutura, os resultados podem ser inconsistentes — o código pode funcionar para tarefas simples, mas ficar bagunçado quando o projeto cresce. O GSD resolve isso criando uma **camada de contexto e planejamento** antes de qualquer linha de código ser escrita.

Pense assim:

> **Sem GSD:** Você pede para a IA "criar um sistema de login" e ela gera algo genérico que talvez não siga as convenções do seu projeto, pule casos de borda ou tome decisões que você não esperava.
>
> **Com GSD:** O sistema pergunta o que você quer, pesquisa as melhores abordagens, cria um plano detalhado, executa em partes gerenciáveis e verifica se o resultado está correto.

---

## Como instalar

O GSD é instalado via `npx` (Node.js precisa estar instalado na sua máquina):

```bash
npx get-shit-done-cc@latest
```

Durante a instalação, você vai escolher:

1. **Qual ferramenta de IA usar** — Claude Code, OpenCode, Cursor, Copilot, Gemini, etc.
2. **Onde instalar** — Global (todos os projetos) ou local (somente o projeto atual)

Para confirmar que a instalação funcionou, rode dentro da sua ferramenta de IA:

```
/gsd-help
```

### Mantendo atualizado

O GSD evolui com frequência. Para atualizar:

```bash
npx get-shit-done-cc@latest
```

---

## A estrutura do fluxo de trabalho

O GSD organiza o desenvolvimento em um ciclo de **5 etapas principais**. Você repete esse ciclo para cada fase do seu projeto:

```
Discussao → Planejamento → Execucao → Verificacao → Entrega
```

Cada fase do projeto (fase 1, fase 2, etc.) passa por essas 5 etapas. Veja cada uma delas:

---

## Etapa 0: Inicializar o projeto

Antes de entrar no ciclo de 5 etapas, você precisa inicializar o projeto uma única vez:

```
/gsd-new-project
```

> **Dica para Junior:** Se o projeto já tem código existente, rode primeiro `/gsd-map-codebase` para que o GSD entenda o que já existe antes de inicializar.

### O que acontece quando você roda esse comando?

1. O sistema faz **perguntas** para entender completamente o que você quer construir (objetivos, restrições, preferências tecnológicas, casos de borda)
2. **Pesquisa** o domínio do problema com agentes paralelos (opcional, mas recomendado)
3. Define os **requisitos** separando o que é v1, v2 e o que está fora do escopo
4. Cria o **roadmap** (mapa de fases), que você precisa aprovar antes de continuar

### Arquivos criados:

| Arquivo | Para que serve |
|---|---|
| `PROJECT.md` | Visão geral do projeto |
| `REQUIREMENTS.md` | Requisitos organizados por versão |
| `ROADMAP.md` | As fases do projeto e o que cada uma entrega |
| `STATE.md` | Estado atual, decisões tomadas e bloqueios |
| `.planning/research/` | Pesquisas realizadas sobre o domínio |

---

## Etapa 1: Discutir a fase

```
/gsd-discuss-phase 1
```

### Por que essa etapa existe?

O roadmap descreve cada fase em apenas 1 ou 2 frases. Isso **não é suficiente** para construir algo do jeito que você imagina. Essa etapa captura suas preferências e decisões **antes** de qualquer código ser planejado ou escrito.

### O que o sistema faz?

Ele analisa a fase e identifica as **zonas cinzas** — decisões que precisam ser feitas e que vão impactar o resultado:

- **Funcionalidades visuais** → Layout, interações, estados vazios
- **APIs/CLIs** → Formato de resposta, tratamento de erros
- **Sistemas de conteúdo** → Estrutura, tom, profundidade
- **Organização** → Critérios de agrupamento, nomenclatura

Para cada área, o sistema faz perguntas até você estar satisfeito com as respostas.

### Arquivo criado:

- `{numero_da_fase}-CONTEXT.md` — Suas decisões registradas, que serão lidas pelo planejador e pelo pesquisador.

> **Dica:** Quanto mais detalhado você for aqui, mais o sistema vai construir o que você realmente quer. Se pular essa etapa, o sistema vai usar padrões razoáveis, mas talvez não seja exatamente o que você esperava.

---

## Etapa 2: Planejar a fase

```
/gsd-plan-phase 1
```

### O que acontece aqui?

1. O sistema **pesquisa** como implementar a fase (com base no CONTEXT.md que você preencheu)
2. **Cria planos** detalhados em formato XML — geralmente 2 a 3 planos atômicos (pequenos o suficiente para executar sem perder qualidade)
3. **Valida** os planos contra os requisitos do projeto; se não passar na validação, o sistema refaz até aprovar

### Como são esses planos?

Os planos são estruturados em XML para que a IA entenda com precisão o que fazer:

```xml
<task type="auto">
  <name>Criar endpoint de login</name>
  <files>src/app/api/auth/login/route.ts</files>
  <action>
    Usar jose para JWT (não jsonwebtoken — problemas com CommonJS).
    Validar credenciais contra a tabela users.
    Retornar httpOnly cookie em caso de sucesso.
  </action>
  <verify>curl -X POST localhost:3000/api/auth/login retorna 200 + Set-Cookie</verify>
  <done>Credenciais válidas retornam cookie, inválidas retornam 401</done>
</task>
```

> Isso garante **instruções precisas, sem suposições**, e com verificação embutida.

### Arquivos criados:

- `{numero_da_fase}-RESEARCH.md` — Pesquisa realizada para embasar o plano
- `{numero_da_fase}-{N}-PLAN.md` — Os planos de execução

---

## Etapa 3: Executar a fase

```
/gsd-execute-phase 1
```

### O que acontece?

1. Os planos são executados em **waves (ondas)** — planos independentes rodam em paralelo; planos com dependências rodam em sequência
2. Cada plano recebe um **contexto fresco** (janela de 200k tokens limpa), evitando a degradação de qualidade que acontece quando o contexto fica muito cheio
3. Cada tarefa gera seu próprio **commit atômico no Git**
4. Ao final, o sistema verifica se o código atinge os objetivos da fase

### O que são "waves"?

Imagine que você precisa construir um e-commerce. Os planos podem ser organizados assim:

```
WAVE 1 (paralelo)         WAVE 2 (paralelo)         WAVE 3
┌──────────┐ ┌──────────┐  ┌──────────┐ ┌──────────┐  ┌──────────┐
│ Modelo   │ │ Modelo   │→ │ API de   │ │ API do   │→ │ UI de    │
│ Usuario  │ │ Produto  │  │ Pedidos  │ │ Carrinho │  │ Checkout │
└──────────┘ └──────────┘  └──────────┘ └──────────┘  └──────────┘
```

- A Wave 1 (modelos) roda em paralelo porque são independentes
- A Wave 2 (APIs) só começa depois que a Wave 1 termina, pois depende dos modelos
- A Wave 3 (UI) depende das APIs da Wave 2

### Arquivos criados:

- `{numero_da_fase}-{N}-SUMMARY.md` — Resumo do que foi implementado
- `{numero_da_fase}-VERIFICATION.md` — Resultado da verificação automática

---

## Etapa 4: Verificar o trabalho

```
/gsd-verify-work 1
```

### Por que verificar manualmente?

A verificação automática confirma que o código existe e os testes passam. Mas você, como desenvolvedor, precisa confirmar que a funcionalidade **funciona como esperado na prática**.

### O que o sistema faz?

1. Lista os **resultados testáveis** — o que você deveria conseguir fazer agora
2. Guia você item por item: "Consegue fazer login com e-mail?" Sim/Não, ou descreva o problema
3. Se algo quebrou, o sistema **diagnostica automaticamente** a causa raiz
4. Cria um **plano de correção** que pode ser executado imediatamente com `/gsd-execute-phase`

### Arquivo criado:

- `{numero_da_fase}-UAT.md` — Resultados dos testes manuais

> **UAT** significa *User Acceptance Testing* — testes de aceitação do usuário. É a etapa onde você confirma que o que foi construído realmente funciona do jeito certo.

---

## Etapa 5: Entregar (Ship)

```
/gsd-ship 1
```

Cria um Pull Request com descrição gerada automaticamente com base no trabalho verificado da fase.

---

## Repetindo o ciclo

Após entregar a fase 1, você repete o ciclo para as próximas fases:

```
/gsd-discuss-phase 2
/gsd-plan-phase 2
/gsd-execute-phase 2
/gsd-verify-work 2
/gsd-ship 2
```

Quando todas as fases do milestone (conjunto de funcionalidades) estiverem prontas:

```
/gsd-complete-milestone   # Arquiva o milestone e cria uma tag de release no Git
/gsd-new-milestone        # Começa o próximo ciclo de desenvolvimento
```

### Atalho: deixar o GSD decidir o próximo passo

```
/gsd-next
```

Esse comando detecta automaticamente em qual etapa você está e executa a próxima ação.

---

## Modo Quick: tarefas rápidas sem planejamento completo

Para tarefas pequenas e pontuais que não precisam de um ciclo completo:

```
/gsd-quick
```

O sistema pergunta o que você quer fazer e executa com as garantias do GSD (commits atômicos, rastreamento de estado), mas sem todo o processo de planejamento.

Exemplos de uso:

```
/gsd-quick
> O que você quer fazer? "Adicionar toggle de dark mode nas configurações"
```

### Flags disponíveis no modo quick:

| Flag | O que faz |
|---|---|
| `--discuss` | Faz perguntas rápidas antes de planejar |
| `--research` | Pesquisa a abordagem antes de executar |
| `--full` | Ativa todas as etapas (discuss + research + validação) |
| `--validate` | Ativa validação do plano + verificação pós-execução |

---

## Visão geral dos comandos principais

### Fluxo principal

| Comando | O que faz |
|---|---|
| `/gsd-new-project` | Inicializa o projeto: perguntas → pesquisa → requisitos → roadmap |
| `/gsd-map-codebase` | Analisa um projeto existente antes de inicializar |
| `/gsd-discuss-phase [N]` | Captura suas decisões de implementação antes de planejar |
| `/gsd-plan-phase [N]` | Pesquisa + planeja + valida a fase |
| `/gsd-execute-phase N` | Executa todos os planos da fase em ondas paralelas |
| `/gsd-verify-work [N]` | Guia você nos testes manuais de aceitação |
| `/gsd-ship [N]` | Cria um PR com descrição automática |
| `/gsd-next` | Detecta automaticamente o próximo passo e executa |
| `/gsd-complete-milestone` | Finaliza e arquiva o milestone |
| `/gsd-new-milestone` | Inicia o próximo milestone |

### Comandos úteis no dia a dia

| Comando | O que faz |
|---|---|
| `/gsd-progress` | Mostra onde você está e o que vem a seguir |
| `/gsd-help` | Lista todos os comandos |
| `/gsd-quick` | Executa uma tarefa avulsa sem planejamento completo |
| `/gsd-fast <texto>` | Tarefa pequena inline — pula o planejamento e executa na hora |
| `/gsd-pause-work` | Pausa o trabalho no meio de uma fase e cria um arquivo de handoff |
| `/gsd-resume-work` | Retoma de onde parou |
| `/gsd-add-todo [desc]` | Registra uma ideia ou tarefa para fazer depois |
| `/gsd-check-todos` | Lista as tarefas pendentes |
| `/gsd-debug [desc]` | Inicia um processo de debug sistemático |
| `/gsd-stats` | Mostra estatísticas do projeto |

---

## Arquivos que o GSD gerencia

O GSD cria e mantém uma pasta `.planning/` no seu projeto. Entender esses arquivos ajuda a acompanhar o que está acontecendo:

| Arquivo/Pasta | Para que serve |
|---|---|
| `PROJECT.md` | Visão e contexto do projeto — lido em todas as sessões |
| `REQUIREMENTS.md` | Requisitos v1/v2 rastreados por fase |
| `ROADMAP.md` | Fases e o que cada uma entrega |
| `STATE.md` | Estado atual: decisões, bloqueios, onde você está |
| `research/` | Pesquisas sobre o domínio e tecnologias |
| `{fase}-CONTEXT.md` | Suas decisões de implementação para a fase |
| `{fase}-RESEARCH.md` | Pesquisa técnica feita antes do planejamento |
| `{fase}-{N}-PLAN.md` | Plano de execução em XML |
| `{fase}-{N}-SUMMARY.md` | Resumo do que foi implementado |
| `{fase}-VERIFICATION.md` | Resultado da verificação automática |
| `{fase}-UAT.md` | Resultado dos testes manuais |
| `todos/` | Ideias e tarefas capturadas |
| `threads/` | Contexto persistente entre sessões |

---

## Configurações importantes

O GSD salva as configurações em `.planning/config.json`. Você pode ajustá-las com `/gsd-settings`.

### Modos de operação

| Configuração | Opções | Padrão | O que controla |
|---|---|---|---|
| `mode` | `interactive`, `yolo` | `interactive` | `interactive` pede confirmação a cada etapa; `yolo` aprova tudo automaticamente |
| `granularity` | `coarse`, `standard`, `fine` | `standard` | Quão detalhado é o planejamento — `fine` cria mais planos menores |

### Perfis de modelo

Controla qual modelo de IA é usado em cada etapa do fluxo:

| Perfil | Planejamento | Execução | Verificação |
|---|---|---|---|
| `quality` | Opus | Opus | Sonnet |
| `balanced` (padrão) | Opus | Sonnet | Sonnet |
| `budget` | Sonnet | Sonnet | Haiku |
| `inherit` | Herda do runtime | Herda do runtime | Herda do runtime |

Para trocar o perfil:

```
/gsd-set-profile budget
```

> Use `inherit` se estiver usando um provedor não-Anthropic (como OpenRouter ou modelos locais), para que o GSD siga a configuração de modelo do seu runtime atual.

---

## Dicas para quem está começando

### 1. Não pule o `/gsd-discuss-phase`
Essa etapa parece opcional, mas faz toda a diferença. Quanto mais você detalhar suas preferências aqui, menos surpresas você vai ter na execução.

### 2. Confie no processo
O GSD foi criado justamente para eliminar o "vibe coding" sem estrutura. Siga o ciclo de 5 etapas e você vai perceber que o resultado é mais previsível e consistente.

### 3. Use `/gsd-next` quando estiver em dúvida
Se você não lembra em qual etapa está ou o que fazer a seguir, `/gsd-next` detecta o estado atual e executa o próximo passo automaticamente.

### 4. Commits atômicos são seus amigos
O GSD faz um commit por tarefa executada. Isso significa que se algo der errado, você consegue reverter exatamente a mudança problemática sem perder todo o trabalho.

### 5. Use `/gsd-quick` para tarefas pontuais
Nem tudo precisa de um ciclo completo. Para ajustes rápidos — um botão, um texto, uma correção pequena — use `/gsd-quick` ou `/gsd-fast`.

---

## Fluxo resumido em uma página

```
INICIO DO PROJETO
      │
      ▼
/gsd-map-codebase      ← (se o projeto já tem código)
      │
      ▼
/gsd-new-project       ← Perguntas → Pesquisa → Requisitos → Roadmap
      │
      ▼
┌─────────────────────────────────────────────┐
│  CICLO POR FASE (repita para cada fase)     │
│                                             │
│  1. /gsd-discuss-phase N   ← Decisoes       │
│  2. /gsd-plan-phase N      ← Planos         │
│  3. /gsd-execute-phase N   ← Codigo         │
│  4. /gsd-verify-work N     ← Testes         │
│  5. /gsd-ship N            ← Pull Request   │
│                                             │
└─────────────────────────────────────────────┘
      │
      ▼
/gsd-complete-milestone    ← Arquiva e cria tag de release
      │
      ▼
/gsd-new-milestone         ← Começa o proximo ciclo
```

---

## Referencia rapida de comandos por situacao

| Situacao | Comando |
|---|---|
| Novo projeto do zero | `/gsd-new-project` |
| Projeto existente sem GSD | `/gsd-map-codebase` depois `/gsd-new-project` |
| Nao sei o que fazer agora | `/gsd-next` ou `/gsd-progress` |
| Tarefa rapida sem planejamento | `/gsd-quick` ou `/gsd-fast <descricao>` |
| Algo quebrou durante a execucao | `/gsd-verify-work N` para diagnosticar |
| Preciso parar no meio de uma fase | `/gsd-pause-work` |
| Voltando depois de uma pausa | `/gsd-resume-work` |
| Quero ver o historico do projeto | `/gsd-stats` |
| Preciso adicionar uma fase nao planejada | `/gsd-insert-phase N` |

---

*Manual criado com base na documentacao oficial do GSD (Get Shit Done) — `github.com/gsd-build/get-shit-done`*
