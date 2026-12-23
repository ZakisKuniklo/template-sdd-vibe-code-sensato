# Fluxo de Desenvolvimento: Vibe Code Sensato (SDD)

O **Vibe Code Sensato** — também referenciado como **SDD (*Specification-Driven Development* / Desenvolvimento Baseado em Especificação)** — é uma metodologia estruturada para criar aplicações e sistemas utilizando Inteligência Artificial. Em vez de tentar gerar uma aplicação inteira com um único prompt genérico, o método divide o trabalho em etapas rigorosas de planejamento, análise, codificação incremental e gestão de memória.

---

## Visão Geral do Processo

O fluxo baseia-se em três pilares fundamentais:
1. **Contexto Padronizado:** Preparar o ambiente com arquivos de instruções antes de iniciar.
2. **Planejamento antes do Código:** Usar a IA como analista de sistemas para documentar regras de negócio e arquitetura antes de gerar linhas de programação (economizando tokens e evitando alucinações).
3. **Execução Incremental e Gestão de Memória:** Construir por partes, validar cada etapa e limpar o contexto entre sessões sem perder o histórico do projeto.

---

## Fase 1: Setup e Preparação do Ambiente

Antes de descrever a ideia do projeto ou escrever código, cria-se a estrutura base para disciplinar a atuação do modelo de IA.

* **Estrutura de Arquivos Esqueleto:** Em uma pasta vazia, inserem-se arquivos padrão de regras e contexto compatíveis com diferentes ferramentas e interfaces (*harnesses*, como Claude Code, Antigravity, Codex, Cursor, etc.), tais como `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `README.md` e o painel vivo `Docs/STATUS.md`.
* **Chat Fixo Consultor (`/init-projeto`) e Conversão de Projetos Existentes (`/convert-projeto`):** Em projetos novos, executa-se `/init-projeto` para validar a estrutura e o catálogo de skills, personalizar `README.md` e `Docs/STATUS.md` e manter **esse chat separado e fixo como Torre de Controle** para consultar o andamento e saber qual a próxima etapa a iniciar. Em **projetos já existentes** (sem estrutura SDD), executa-se primeiro **`/convert-projeto`**, que varre código e documentação de forma não-destrutiva e grava `Docs/CONTEXTO_CONVERSAO.md` + registro em `Docs/sessoes/` + `Docs/STATUS.md` para alimentar as demais skills em modo engenharia reversa assistida.
* **Isolamento do Código-Fonte e Git (`./<nome-do-repositorio>/`):** Todo o código-fonte, testes, `.gitignore`, `README.md` técnico e o próprio `git init` da aplicação ficam isolados em uma subpasta dedicada (`./<nome-do-repositorio>/`, formalizada no TRD e criada na `ETP-00`), mantendo `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md` e `CLAUDE.md` fora do repositório Git da aplicação *(em projetos legados convertidos com `.git/` na raiz, a estratégia de isolamento é decidida no `/spec-trd` sem mover arquivos na Fase 1)*.
* **Um Chat Novo e uma *Skill* Especialista por Etapa:** Cada etapa subsequente é conduzida em um **chat novo e limpo** com sua *skill* e persona específica (`/spec-brd`, `/spec-prd`, `/spec-trd`, `/plano-implantacao`, `/executar-etapa`, `/auditoria-qa`), todas validadas quanto à segurança e conectadas por `Docs/STATUS.md`.

---

## Fase 2: Fluxo de Análise e Especificação

Nesta fase, a IA assume o papel de um **Analista de Sistemas**. O objetivo é extrair todas as definições do usuário por meio de entrevistas estruturadas antes de pensar na implementação técnica.

### 2.1. Levantamento de Negócio (BRD — `/spec-brd`)
* **Papel e Acionamento:** Em um chat novo, aciona-se `/spec-brd` (Analista de Negócios / Requisitos).
* **Dinâmica de Entrevista:** A IA faz perguntas em blocos de até 4 perguntas (sem teto fixo de rodadas) para não sobrecarregar o usuário, explorando o propósito do sistema, perfis de usuário, escopo e regras de negócio com exceções. Nesta etapa, evita-se falar sobre linguagens de programação ou frameworks.
* **Entregável:** Consolida as respostas no **BRD** (`Docs/BRD.md` — *Business Requirements Document*).

### 2.2. Especificação de Produto (PRD — `/spec-prd`)
* **Papel e Acionamento:** Em um chat novo após o BRD aprovado, aciona-se `/spec-prd` (Product Owner — dispensável apenas em projetos Enxutos muito simples mediante registro formal nas Seções `8.4` e `13` do BRD).
* **Dinâmica de Entrevista:** A IA traduz o BRD em jornadas, mapa de telas (`TEL-xx` + Mermaid), recorte rigoroso de `MVP (Essencial)` vs. `Pós-MVP`, requisitos funcionais e critérios de aceite BDD (`CA-xx.x`).
* **Entregável:** Gera o **PRD** (`Docs/PRD.md` — *Product Requirements Document*).

### 2.3. Especificação Técnica (TRD — `/spec-trd`)
* **Papel e Acionamento:** Com BRD e PRD aprovados (ou dispensa formal), abre-se um chat novo com `/spec-trd` (Arquiteto de Software / Analista de Sistemas).
* **Dinâmica de Entrevista:** A IA levanta requisitos técnicos (`RT-xx`) e debate com o usuário **quais** tecnologias usar (`ADR-xx`) e **como** utilizá-las (`DIR-xx`), além de dados, integrações, testes e linha de base de segurança (`SEC-xx`).
* **Entregável:** Gera o **TRD** (`Docs/TRD.md` — *Technical Requirements Document*), que servirá como o guia técnico definitivo para a fase de código.

---

## Fase 3: Fluxo de Codificação, Testes e Validação

Somente após o alinhamento documental (BRD/PRD e TRD) a IA começa a escrever código, mantendo um ritmo controlado.

### 3.1. Plano de Implantação
* A IA lê os documentos de especificação e quebra o desenvolvimento em etapas lógicas e incrementais (em vez de tentar entregar tudo de uma vez).
* Define-se o escopo inicial para alcançar rapidamente um **MVP (Mínimo Produto Viável)** funcional (por exemplo, estruturando primeiro a interface e os fluxos principais).

### 3.2. Desenvolvimento Iterativo e Testes
* O código é gerado etapa por etapa conforme o plano.
* Ao concluir cada bloco funcional, a IA cria testes para verificar o comportamento do que foi construído.
* O usuário testa, valida se o resultado atende ao esperado, solicita ajustes pontuais e, somente após a aprovação, autoriza o avanço para a próxima etapa do plano.

### 3.3. Auditoria de QA, Testes, Segurança e UX (`auditoria-qa`)
* **Por que deixar para uma auditoria independente?** Exigir regras complexas de segurança ou perfeccionismo precoce nos primeiros prompts trava a criação do MVP; além disso, quem desenvolve não deve se autoaprovar.
* **Auditoria Independente (Auditor Puro — 4 Modos):** Assim que o MVP funcional está pronto (ou em auditorias parciais, **Auditoria de Baseline** para projetos convertidos já em produção, e re-auditorias), aciona-se `/auditoria-qa`. A IA revisa todos os documentos criados, audita os testes do desenvolvedor, **cria e incorpora novos testes** dentro de `./<nome-do-repositorio>/` (mantendo ativos como `Red` os testes que provarem bugs reais), audita **segurança (`VUL-xx`)** e **experiência do usuário (UX)**, explica claramente ao usuário o que está acontecendo com o produto, registra o relatório e melhorias futuras (`MEL-xx`) em `Docs/auditorias/` (fora do Git da aplicação) e informa a **ordem exata das etapas do fluxo** que devem ser acionadas para corrigir os achados antes do lançamento (*deploy*).

---

## Prática Transversal: Gestão de Contexto entre Sessões

Conversas muito longas degradam a qualidade das respostas da IA devido ao limite e à poluição da janela de contexto. Por isso, **cada etapa especialista roda em um chat novo e limpo**, enquanto o **chat fixo de `/init-projeto`** serve como Torre de Controle permanente. Para gerir a memória entre sessões, utilizam-se dois comandos transversais:

| Comando | Momento de Uso | Função no Fluxo |
| :--- | :--- | :--- |
| **`/encerrar`** | Ao concluir uma etapa (antes de trocar de chat) ou ao notar que o chat atual ficou extenso. | Compacta todas as decisões tomadas, alterações feitas e o estado atual do projeto em `Docs/sessoes/` e atualiza `Docs/STATUS.md`. |
| **`/retomar`** | Ao abrir um chat novo para **continuar a mesma etapa** interrompida ou longa *(ao iniciar uma nova etapa desbloqueada, pode-se acionar `/<proxima-skill>` diretamente no novo chat)*. | Lê `Docs/STATUS.md`, o último resumo salvo em `Docs/sessoes/` e apenas os documentos necessários para a fase atual, restaurando o contexto sem desperdício de tokens. |