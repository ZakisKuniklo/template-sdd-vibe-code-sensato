# Modelos de Consultoria, Prontidão e Handoff (`init-projeto`)

Carregue este recurso sob demanda nos Modos 1 e 2 da skill `init-projeto` para entregar orientações padronizadas, claras e acionáveis ao usuário.

---

## Modelo 1 — Briefing de Setup Concluído e Orientação de Chat Fixo (Modo 1)

```markdown
### Projeto Inicializado — [Nome do Projeto]

* **Perfil SDD:** `Enxuto` | `Completo`
* **Arquivos personalizados:** `README.md` (governança SDD) e `Docs/STATUS.md`
* **Repositório de Código (Isolamento Git):** `<./<nome-do-repositorio>/ | A definir no /spec-trd>` *(o `git init` da aplicação será inicializado isolado dentro dessa subpasta na `ETP-00`, fora de `Docs/` e `.agents/`)*
* **Catálogo de Skills Validado (10/10):** `init-projeto`, `convert-projeto`, `spec-brd`, `spec-prd`, `spec-trd`, `plano-implantacao`, `executar-etapa`, `auditoria-qa`, `encerrar`, `retomar`

#### Recomendação Importante: Mantenha Este Chat Separado (Torre de Controle)
Deixe **este chat fixo/separado** durante todo o projeto (dica: renomeie ou fixe esta conversa como **"Torre de Controle — [Nome do Projeto]"**).
* **Cada etapa do projeto será feita em um chat novo e limpo**, usando uma skill especialista diferente.
* **Sempre que concluir uma etapa ou tiver dúvida**, volte para este chat: eu releio `Docs/STATUS.md` e os documentos atualizados, mostro o andamento geral e entrego o comando exato da próxima etapa.

#### Próxima Etapa — Fase 2.1: Levantamento de Negócio (`spec-brd`)
* **Papel que vai atuar no novo chat:** Analista de Negócios / Analista de Requisitos
* **Objetivo:** Definir problema, objetivos, perfis, escopo e regras de negócio (sem falar de tecnologia ainda).
* **Checklist de Prontidão (o que ter em mente antes de começar):**
  - [ ] Qual dor ou problema real o projeto resolve hoje;
  - [ ] Quem vai usar o sistema e o que cada perfil pode fazer;
  - [ ] Principais regras de negócio, limites e o que **não** entra na primeira versão.
* **O que fazer agora:** Abra um **chat novo e limpo** neste workspace e digite:
  ```text
  /spec-brd
  ```
*(Ao aprovar o BRD naquele chat, execute `/encerrar` lá e volte aqui quando quiser conferir a próxima etapa!)*
```

---

## Modelo 2 — Painel de Acompanhamento e Handoff (Modo 2 — Consultor)

```markdown
### Torre de Controle — Andamento de [Nome do Projeto]

* **Perfil SDD:** `<Enxuto | Completo>` | **Repositório de Código:** `<./<nome-do-repositorio>/ | Legado na raiz | A definir no TRD>` | **Sincronizado em:** `YYYY-MM-DD HH:MM`
* **Fase / Etapa Atual:** `<ex.: Fase 2.2 — Pronto para PRD | Fase 3.2 — ETP-02 Aprovada | Fase 3.3 — Reprovado (Aguardando Correções)>`

#### Progresso das Fases
* `[x/ ]` **Fase 1** — Setup (`/init-projeto`) ou Conversão (`/convert-projeto`)
* `[x/ ]` **Fase 2.1** — BRD (`Docs/BRD.md`: `<Status>`)
* `[x/ ]` **Fase 2.2** — PRD (`Docs/PRD.md`: `<Status ou Dispensado>`)
* `[x/ ]` **Fase 2.3** — TRD (`Docs/TRD.md`: `<Status>`)
* `[x/ ]` **Fase 3.1** — Plano de Implantação (`Docs/PLANO_IMPLANTACAO.md`: `<Status ou N/A até Auditoria de Baseline>`)
* `[x/ ]` **Fase 3.2** — Execução Iterativa (`<X/Y etapas ETP-xx aprovadas>`)
* `[x/ ]` **Fase 3.3** — Auditoria QA (`<Último Veredito ou Pendente>`)

#### Pendências, Bloqueios e Radar
* **Bloqueios abertos:** `<ex.: Nenhum | BRD/PEN-01 (Bloqueante) | CONV-01 | QA/BUG-01, QA/VUL-01 (2 testes Red)>`
* **Fila de Melhorias Futuras (`MEL-xx`):** `<N itens registrados para avaliar após o MVP>`

#### Próxima Etapa Recomendada: `<Nome da Fase / Skill>`
* **Papel no novo chat:** `<ex.: Product Owner (PO) | Arquiteto / Analista de Sistemas | Tech Lead | Desenvolvedor Sênior | Auditor Independente>`
* **Motivo:** `<1–2 frases explicando por que esta é a etapa exata segundo os portões SDD>`
* **Checklist de Prontidão:**
  - [ ] `<Item de preparação 1 da tabela abaixo>`
  - [ ] `<Item de preparação 2 da tabela abaixo>`
* **Comando Pronto (abra um chat novo e limpo e cole):**
  ```text
  <ex.: /spec-prd  |  /retomar (para continuar etapa em andamento)  |  /executar-etapa corrigir BUG-01 e VUL-01 do relatório Docs/auditorias/...>
  ```
*(Mantenha este chat reservado para acompanhamento e consultoria; execute a etapa acima em um chat novo separado.)*
```

---

## Tabela de Referência — Roteamento, Papéis e Checklists de Prontidão por Etapa

Use esta matriz para montar o handoff exato do Modelo 2:

| Próxima Skill | Papel (Persona) | Regra de Abertura no Novo Chat | Checklist de Prontidão para o Usuário |
| :--- | :--- | :--- | :--- |
| **`/convert-projeto`** | Analista de Descoberta (*Brownfield*) | **Chat inicial de conversão → `/convert-projeto`** *(antes de `spec-brd` em projetos existentes)* | Saber se o projeto está em andamento ou em produção, quais pastas/docs antigos são confiáveis ou obsoletos e se deseja manter `README.md` intacto. |
| **`/spec-brd`** | Analista de Negócios / Requisitos | **Novo chat → `/spec-brd`** *(ou `/retomar` se BRD já está `Em Revisão`)* | Ter clareza da dor atual, perfis de usuário, principais regras/exceções e do que fica fora do MVP *(em projetos convertidos, revisar inferências de `Docs/CONTEXTO_CONVERSAO.md`)*. |
| **`/spec-prd`** | Product Owner (PO) | **Novo chat → `/spec-prd`** *(após BRD `Aprovado`)* | Saber o canal desejado (web, mobile, CLI, API), os fluxos principais de uso e o que é indispensável na v1. |
| **`/spec-trd`** | Arquiteto / Analista de Sistemas | **Novo chat → `/spec-trd`** *(após BRD + PRD `Aprovado` ou dispensa formal)* | Saber onde pretende rodar/hospedar, restrições de custo/ambiente, preferência de tecnologia e confirmar o nome/layout da pasta isolada `./<nome-do-repositorio>/`. |
| **`/plano-implantacao`** | Tech Lead Consultivo | **Novo chat → `/plano-implantacao`** *(após TRD `Aprovado`, em remediações pós-auditoria ou `Auditoria de Baseline` sem plano)* | Saber qual fluxo gostaria de ver funcionando mais cedo, se prefere testes Modo A (documental) ou Modo B (TDD) e qual estratégia de Git adotar dentro de `./<nome-do-repositorio>/`. |
| **`/executar-etapa`** *(nova `ETP-xx`)* | Desenvolvedor Sênior SDD | **Novo chat → `/executar-etapa`** *(1 chat limpo por etapa `ETP-xx`)* | Estar pronto para validar o Micro-Plano antes do código e testar o roteiro manual ao final da etapa (código e Git operam isolados em `./<nome-do-repositorio>/`). |
| **`/executar-etapa`** *(etapa em andamento)* | Desenvolvedor Sênior SDD | **Novo chat → `/retomar` → `/executar-etapa`** | Recuperar a última sessão em `Docs/sessoes/` antes de retomar ajustes (`Em Ajuste` / `Em Execução`). |
| **`/executar-etapa`** *(correção pós-auditoria)* | Desenvolvedor Sênior SDD | **Novo chat → `/executar-etapa`** informando relatório e IDs (`BUG-xx`, `VUL-xx`, `UX-xx`, `TST-xx` — Modelo 1B) | Conferir no relatório de `Docs/auditorias/` quais IDs foram direcionados ao Grupo 3 (somente quando já existe `Docs/PLANO_IMPLANTACAO.md`). |
| **`/auditoria-qa`** | Auditor Independente (QA/Sec/UX) | **Novo chat → `/auditoria-qa`** *(4 modos: Pós-MVP, Parcial, Auditoria de Baseline ou Re-auditoria)* | Confirmar se o ambiente em `./<nome-do-repositorio>/` está pronto para rodar testes/build (e preview/browser, se houver UI) e validar o Plano de Auditoria. |

---

## Modelo 3 — Guia de Abertura do Ciclo `v2+` (Evolução Pós-MVP)

Use quando o MVP já estiver com veredito **`Aprovado para Lançamento`** ou **`Aprovado com Ressalvas`** na Fase 3.3 e o usuário quiser evoluir o produto a partir dos `MEL-xx`:

```markdown
### MVP Validado — Como Abrir a Evolução (`v2+`) com Segurança

Seu MVP passou pela Auditoria QA (`<Veredito Formal>`). Na Seção 7 do relatório `[<relatorio>](./Docs/auditorias/<relatorio>)` há **`<N>` melhorias sugeridas (`MEL-xx`)** e itens `Pós-MVP` preservados.

**Passo a passo recomendado para iniciar a `v2+`:**
1. Escolha quais `MEL-xx` (e eventuais `LAP-xx`) entrarão no escopo da próxima versão (`v2.0`).
2. Abra um **chat novo e limpo** na menor fase impactada pelo recorte escolhido:
   * **Mudança de regra de negócio / novo perfil / escopo de negócio:** inicie por **`/spec-brd`** → `/spec-prd` → `/spec-trd` → `/plano-implantacao` → `/executar-etapa` → `/auditoria-qa`.
   * **Nova tela/funcionalidade dentro das mesmas regras de negócio:** inicie por **`/spec-prd`** → `/spec-trd` → `/plano-implantacao` → `/executar-etapa` → `/auditoria-qa`.
   * **Melhoria puramente técnica/arquitetural sem mudar telas ou negócio:** inicie por **`/spec-trd`** → `/plano-implantacao` → `/executar-etapa` → `/auditoria-qa`.
3. Se quiser, podemos revisar juntos aqui os `MEL-xx` para você decidir quais priorizar antes de abrir o novo chat!
```
