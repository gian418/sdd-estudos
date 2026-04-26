# BMAD vs GSD em SDD

## Visao Geral

No contexto de Spec Driven Development (SDD), BMAD e GSD representam duas abordagens de uso de IA para desenvolvimento de software com maior formalizacao, rastreabilidade e controle de contexto.

Embora ambos tenham como objetivo reduzir improvisacao e aumentar previsibilidade, eles se diferenciam na prioridade dada a descoberta, planejamento e governanca, em contraste com velocidade, automacao e execucao incremental.

Neste texto, "framework" designa um sistema de trabalho orientado por processos, artefatos e agentes de IA.

## BMAD

BMAD significa **BMad Method**.

### Definicao

BMAD e um framework orientado a produto, planejamento e estruturacao do problema antes da implementacao. Sua premissa e que a qualidade do codigo gerado depende da qualidade do contexto produzido nas etapas anteriores.

Na documentacao oficial, BMAD se organiza como um conjunto de **skills**, **agentes nomeados** e **customizacoes**. Isso significa que a experiencia nao e apenas um menu de comandos: ela combina capacidade operacional, continuidade de persona e adaptacao ao contexto do projeto.

### Funcionamento

O fluxo tende a seguir uma progressao de maior abstracao para menor abstracao:

- Analise da ideia
- Pesquisa de dominio, mercado ou viabilidade tecnica
- Definicao de requisitos e escopo
- Decisoes de arquitetura
- Decomposicao em epicos e historias
- Implementacao assistida por agentes
- Revisao e validacao

Na pratica, os agentes sao associados a papéis como analista, product manager, arquiteto, designer, desenvolvedor e redator tecnico. Cada um cobre uma parte do ciclo e pode acionar workflows especificos.

### Estrutura de agentes

| Agente | Papel | Foco principal |
|---|---|---|
| Mary | Analista | Brainstorming, pesquisa e brief |
| John | Product Manager | PRD, epicos, historias e prontidao |
| Winston | Arquiteto | Arquitetura e decisoes tecnicas |
| Amelia | Desenvolvedor | Implementacao, quick dev e code review |
| Sally | UX Designer | Especificacao de UX |
| Paige | Technical Writer | Documentacao e validacao de docs |

### Contexto de projeto

Um diferencial importante do BMAD e o uso de `project-context.md`, descrito como uma especie de "constituicao" do projeto. Esse arquivo registra regras de stack, convencoes, restricoes tecnicas e criterios de implementacao que devem guiar os agentes em todas as etapas.

Isso faz com que o framework nao dependa apenas de prompts pontuais: ele acumula contexto reutilizavel para manter consistencia entre arquitetura, historia e implementacao.

### Fluxo de uso

O BMAD nao e apenas linear. Ele contempla:

- analise opcional para explorar o problema
- planejamento formal com PRD e UX
- solutioning com arquitetura e stories
- implementacao guiada por historias
- um caminho mais curto de quick dev para tarefas pequenas

O modo **Quick Dev** e relevante porque mostra que o framework tambem reconhece cenarios em que o processo completo seria excessivo. Nesse caso, a prioridade passa a ser comprimir a intencao, definir um caminho seguro e executar com menos intervencoes humanas.

### Quadro sintetico

| Dimensao | Descricao |
|---|---|
| Foco principal | Descoberta, planejamento e arquitetura |
| Unidades de saida | PRD, arquitetura, epicos, historias |
| Nivel de formalizacao | Alto |
| Perfil de uso | Projetos complexos, ambiguidade elevada ou necessidades de alinhamento forte |

### Vantagens

| Vantagem | Impacto pratico |
|---|---|
| Maior clareza antes de codar | Reduz decisoes prematuras |
| Melhor rastreabilidade | Facilita relacao entre requisito e entrega |
| Adequado para equipes | Favorece alinhamento entre participantes |
| Bom para problemas complexos | Ajuda a lidar com incerteza e dependencias |
| Agentes especializados | Distribui o trabalho por responsabilidade |
| Contexto persistente | Reduz inconsistencias entre fases |

### Limites

| Limite | Efeito pratico |
|---|---|
| Maior custo de processo | Aumenta o tempo ate a implementacao |
| Mais artefatos intermediarios | Pode gerar sobrecarga documental |
| Menor agilidade para tarefas simples | Pode parecer excessivo em escopos pequenos |
| Risco de burocratizacao | Pode perder eficiência se aplicado rigidamente |
| Curva de aprendizado | Exige familiaridade com o fluxo e com os agentes |
| Dependencia de boa configuracao | A qualidade cai se o contexto do projeto estiver fraco |

## GSD

GSD significa **Get Shit Done**.

### Definicao

GSD e um framework voltado a execucao pragmatica com forte apoio de context engineering, automacao e verificacao. Sua proposta e reduzir friccao operacional e manter o contexto util sempre pequeno, explicito e acionavel.

Na pratica, o GSD se apresenta como uma camada operacional para desenvolver com IA de forma mais confiavel. Ele organiza o trabalho em artefatos persistentes, fluxos de fase, subagentes especializados e verificacoes explicitas, de modo que a memoria do projeto nao dependa apenas da janela de contexto do modelo.

### Principios operacionais

O desenho do GSD pode ser resumido em cinco ideias centrais:

| Principio | Descricao |
|---|---|
| Comprimir intencao primeiro | Transformar uma ideia solta em um objetivo claro antes de executar |
| Roteamento minimo seguro | Escolher o caminho mais curto que ainda preserve qualidade |
| Executar por fases | Dividir o trabalho em etapas pequenas e verificaveis |
| Diagnosticar no nivel correto | Corrigir o problema na camada onde ele surgiu |
| Reintroduzir o humano so quando necessario | Reduzir interrupcoes sem eliminar validacao |

### Estrutura de artefatos

O GSD e fortemente orientado a arquivos de contexto e planejamento. Alguns dos artefatos centrais sao:

| Arquivo / Pasta | Funcao |
|---|---|
| `PROJECT.md` | Visao do projeto e contexto sempre carregado |
| `REQUIREMENTS.md` | Requisitos e recortes de escopo |
| `ROADMAP.md` | Sequenciamento das fases |
| `STATE.md` | Estado corrente, bloqueios e memoria da sessao |
| `CONTEXT.md` | Decisoes de implementacao da fase |
| `RESEARCH.md` | Resultado da pesquisa da fase |
| `PLAN.md` | Plano atomico de execucao |
| `SUMMARY.md` | Resumo do que foi realizado |
| `VERIFICATION.md` | Resultado da verificacao da fase |
| `UI-SPEC.md` | Contrato de design para front-end |
| `.planning/spikes/` | Experimentos de viabilidade |
| `.planning/sketches/` | Prototipos HTML e variacoes visuais |

### Ciclo de trabalho

O fluxo principal do GSD e iterativo e orientado a milestone:

1. Inicializacao do projeto com perguntas, pesquisa e roadmap.
2. Discussao de fase para consolidar preferencias e decisoes.
3. Planejamento com pesquisa e validacao do plano.
4. Execucao em waves, com paralelismo quando possivel.
5. Verificacao humana e tecnica do resultado.
6. Encerramento da fase, ship e continuidade para a proxima.

Esse modelo permite que o sistema funcione tanto em projetos novos quanto em bases legadas, inclusive com mapeamento de codebase antes do planejamento.

### Recursos avancados

O repositorio oficial mostra que o GSD vai alem do fluxo basico e oferece mecanismos complementares:

| Recurso | Objetivo |
|---|---|
| `discuss` vs `assumptions` | Coleta de contexto por entrevista ou por analise do codigo |
| `ui-phase` e `ui-review` | Contrato de design e auditoria visual para front-end |
| `spike` e `sketch` | Validacao tecnica e exploracao visual antes do plano |
| `backlog` e `threads` | Captura de ideias e contextos persistentes |
| `workstreams` | Trabalho paralelo com isolamento de estado |
| `map-codebase` | Leitura estruturada de repositorios legados |
| `security` hooks | Defesa contra injecao de prompt e inconsistencias operacionais |

### Validacao e qualidade

Um elemento distintivo do GSD e a presenca de gates de qualidade e verificacao em diferentes niveis:

- verificacao de plano antes da execucao
- validacao humana apos a implementacao
- revisao de codigo e auditorias adicionais
- mapeamento entre requisitos e testes
- defesa contra perda de contexto e drift de escopo

Em termos metodologicos, isso aproxima o GSD de um sistema de orquestracao de desenvolvimento assistido por IA, e nao apenas de uma colecao de prompts.

### Funcionamento

O fluxo tende a organizar o trabalho em ciclos curtos e iterativos:

- Inicializacao do projeto
- Captura de decisoes e contexto
- Planejamento por fase
- Execucao em paralelo quando possivel
- Verificacao tecnica e humana
- Repeticao do ciclo por fase ou milestone

### Context engineering e memoria do projeto

O GSD assume que modelos de IA degradam quando o contexto fica longo, difuso ou inconsistente. Por isso, o framework distribui o conhecimento em arquivos pequenos, com responsabilidades claras, e usa subagentes com contexto fresco para evitar acumulacao de ruido.

Isso explica por que o sistema enfatiza:

- fases pequenas
- planos atomicos
- commits por tarefa
- verificacao em cada etapa
- workstreams e worktrees para evitar colisoes

### Quadro sintetico

| Dimensao | Descricao |
|---|---|
| Foco principal | Execucao, automacao e contexto operacional |
| Unidades de saida | Planos, sumarios, verificacoes, commits atomicos |
| Nivel de formalizacao | Medio a alto |
| Perfil de uso | Trabalho incremental, continuo, com foco em entrega e confiabilidade |

### Vantagens

| Vantagem | Impacto pratico |
|---|---|
| Maior velocidade de entrega | Reduz atrito operacional |
| Contexto mais controlado | Diminui perda de informacao ao longo do fluxo |
| Boa mecanica de verificacao | Aumenta confiabilidade da saida gerada |
| Forte apoio a paralelismo | Melhora eficiencia em tarefas independentes |
| Artefatos persistentes | Facilita continuidade entre sessoes |
| Boa adaptacao a brownfield | Ajuda a incorporar contexto de bases ja existentes |

### Limites

| Limite | Efeito pratico |
|---|---|
| Menor profundidade na descoberta | Pode ser insuficiente em fases exploratorias |
| Dependencia de contexto inicial | Erros de entrada afetam todo o fluxo |
| Forte opiniao de processo | Pode exigir adaptacao ao seu modo de trabalho |
| Fragmentacao do escopo | Risco de dividir demais sem necessidade |
| Complexidade interna elevada | Apesar de parecer simples, o sistema por tras e sofisticado |

## Comparacao Direta

### Quadro comparativo

| Dimensao | BMAD | GSD |
|---|---|---|
| Enfase principal | Planejamento e descoberta | Execucao e automacao |
| Melhor momento de uso | Antes da implementacao, com ambiguidade | Quando o objetivo ja esta bem definido |
| Tipo de contexto | Amplo e progressivo | Enxuto e operacional |
| Ritmo de trabalho | Mais deliberado | Mais rapido |
| Estrutura processual | Mais formal | Mais pragmatica |
| Adequacao a projetos grandes | Alta | Alta, mas com foco em entrega |
| Adequacao a tarefas pequenas | Media | Alta |

### Interpretacao comparativa

BMAD tende a funcionar melhor quando o problema ainda precisa ser compreendido, validado e traduzido em requisitos e arquitetura. GSD tende a funcionar melhor quando a decisao principal ja foi tomada e o objetivo e executar com eficiencia e consistencia.

### Tabela de decisao

| Situacao pratica | Melhor escolha | Motivo |
|---|---|---|
| Ideia ainda vaga, com incertezas relevantes | BMAD | Favorece descoberta, refinamento e alinhamento conceitual |
| Necessidade de definir requisitos e arquitetura | BMAD | Organiza o problema antes da implementacao |
| Escopo claro e necessidade de entrega rapida | GSD | Prioriza execucao com menos atrito |
| Projeto legado com necessidade de continuidade | GSD | Trabalha bem com contexto persistente e mapeamento de codebase |
| Time que precisa de governanca mais forte | BMAD | Oferece mais formalizacao e rastreabilidade |
| Trabalho pequeno, mas ainda sujeito a risco tecnico | GSD | Mantem o fluxo enxuto sem abrir mao de verificacao |
| Front-end com necessidade de contrato visual | GSD | Possui etapa propria de UI spec e review |
| Problema tecnico incerto e dependente de viabilidade | GSD | Suporta spikes e validacao da abordagem antes do plano |

## Quando Usar Cada Um

- Use **BMAD** quando o problema ainda estiver mal definido, houver necessidade de pesquisa e o risco de construir a coisa errada for relevante.
- Use **GSD** quando o escopo estiver relativamente claro e a prioridade for transformar contexto em entrega com menor friccao.

## Conclusao

Em termos conceituais, BMAD e mais forte na construcao da base cognitiva do projeto, enquanto GSD e mais forte na operacionalizacao dessa base em execucao rapida e verificavel.

Portanto, BMAD privilegia entendimento e estrutura; GSD privilegia ritmo e entrega. Em muitos cenarios, eles podem ser complementares: primeiro estrutura-se melhor o problema com BMAD e, em seguida, executa-se com a disciplina operacional do GSD.

## Referencias

- BMAD Method, documentacao oficial: `https://docs.bmad-method.org/`
- GSD, repositorio oficial: `https://github.com/gsd-build/get-shit-done`
- GSD User Guide: `https://github.com/gsd-build/get-shit-done/blob/main/docs/USER-GUIDE.md`
