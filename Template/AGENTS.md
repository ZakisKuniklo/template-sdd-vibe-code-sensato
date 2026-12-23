# AGENTS.md — Regras Permanentes do Projeto (Metodologia SDD / Vibe Code Sensato)

Este arquivo é a **fonte única de verdade** de governança para qualquer agente de IA (Antigravity, Gemini CLI, Claude Code, Codex, Cursor) que operar neste repositório.

---

## 1. Princípios Inegociáveis do SDD

1. **Especificação antes do Código:** **nunca** gerar código-fonte de aplicação antes que os documentos obrigatórios da Fase 2 estejam com status **`Aprovado`**:
   * `Docs/BRD.md` (`Aprovado`);
   * `Docs/PRD.md` (`Aprovado` — **ou** formalmente `Dispensado` no Perfil Enxuto, com registro nas Seções `8.4` e `13` do `Docs/BRD.md` e em `Docs/STATUS.md`);
   * `Docs/TRD.md` (`Aprovado`).
2. **Ordem obrigatória das fases:**
   `Fase 1 (Setup /init-projeto ou Conversão /convert-projeto)` → `Fase 2.1 (BRD)` → `Fase 2.2 (PRD, se não dispensado)` → `Fase 2.3 (TRD)` → `Fase 3.1 (Plano de Implantação)` → `Fase 3.2 (Execução Iterativa por Etapa)` → `Fase 3.3 (Auditoria de QA, Testes, Segurança e UX)`.
   *(Em projetos existentes convertidos via `/convert-projeto`, todas as skills especialistas consomem automaticamente `Docs/CONTEXTO_CONVERSAO.md` em modo engenharia reversa assistida, mantendo a entrevista obrigatória de validação com o usuário.)*
3. **Disciplina de entrevista e portões de bloqueio:**
   * Fazer perguntas em blocos de **no máximo 4 por turno**, sem teto fixo de rodadas até eliminar ambiguidades.
   * Apresentar resumo executivo e aguardar confirmação explícita antes de gravar documentos definitivos ou iniciar codificação (Micro-Plano).
   * Qualquer pendência `PEN-xx` de criticidade **`Bloqueante`** impede a aprovação do documento da respectiva fase.
   * Nunca alterar documentos de fases anteriores silenciosamente — toda divergência exige sinalização explícita e sincronização com o aval do usuário.
4. **Foco no MVP e zero *scope creep*:** não implementar itens `Pós-MVP` nem melhorias grandes (`MEL-xx`) durante as etapas do MVP; registrar lapidações pequenas em `LAP-xx` e melhorias futuras em `MEL-xx` (passando pelo QA primeiramente).
5. **Isolamento do Código-Fonte e Git (`./<nome-do-repositorio>/`):**
   * Todo código-fonte, testes, manifestos, `.gitignore` e `README.md` técnico da aplicação ficam em uma **pasta dedicada (`./<nome-do-repositorio>/`)** dentro do workspace SDD, com `git init` inicializado **exclusivamente dentro dessa pasta** na `ETP-00` — mantendo `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md` e `CLAUDE.md` fora do repositório Git da aplicação.
   * **Exceção não-destrutiva (projetos convertidos legados):** quando um projeto pré-existente já possuir `.git/` na raiz do workspace, **não** mover arquivos nem alterar `.git/` sem autorização; o `/spec-trd` debaterá com o usuário reorganizar na subpasta dedicada vs. isolar os artefatos SDD no `.gitignore`/`.git/info/exclude`.
6. **Segurança operacional e Git transparente:**
   * **Nunca** escrever segredos reais (chaves, senhas, tokens, conteúdo de `.env`) em código, testes, relatórios ou `Docs/sessoes/`.
   * **Nunca** executar `git commit`, `git merge`, `git push` ou comandos destrutivos (`git reset --hard`, `rm -rf`) sem apresentar todos os detalhes (branch, arquivos exclusivamente de `./<nome-do-repositorio>/`, ausência de segredos e de `Docs/`/`.agents/`, mensagem completa e comandos exatos com `git -C ./<nome-do-repositorio>`) e receber autorização expressa do usuário.
7. **Idioma padrão:** Português (PT-BR), mantendo siglas e termos técnicos consagrados em inglês (BRD, PRD, TRD, MVP, API, Stack, BDD, TDD, QA, UX).

---

## 2. Arquitetura de Chats Separados e Gestão de Contexto

Para evitar poluição da janela de contexto e garantir separação de papéis (*segregation of duties*):

* **Chat Fixo do Consultor (`/init-projeto`):** manter **um chat dedicado e separado** para inicializar projetos novos e servir como **Torre de Controle** permanente (inclusive durante e após a conversão de projetos existentes via `/convert-projeto`). Sempre que quiser saber o andamento geral, pendências abertas ou qual etapa iniciar agora, volte a esse chat — ele relê `Docs/STATUS.md` e os artefatos de `Docs/` e entrega o comando pronto para o próximo chat especialista.
* **Um Chat Novo por Etapa Especialista:** cada fase (e cada etapa `ETP-xx` da Fase 3.2) deve ser executada em **um chat novo e limpo**, acionando sua skill específica.
* **Quando acionar a próxima skill direto vs. usar `/encerrar` + `/retomar`:**
  * **Ao encerrar uma etapa:** execute `/encerrar` para gravar o resumo em `Docs/sessoes/` e atualizar `Docs/STATUS.md`.
  * **Ao iniciar uma nova etapa (fase seguinte):** abra um chat novo e chame **diretamente** a próxima skill (ex.: `/spec-prd`, `/spec-trd`, `/plano-implantacao`), pois cada skill já lê `Docs/STATUS.md` e os documentos aprovados necessários sem duplicar leitura.
  * **Ao continuar a mesma etapa em outro chat** (conversa longa, pausa ou retomada de uma `ETP-xx` em andamento): abra um chat novo com **`/retomar`** primeiro para restaurar o resumo da última sessão antes de continuar.

---

## 3. Convenção Única de IDs (Rastreabilidade sem Colisões)

| Fase / Documento | Prefixos Oficiais |
| :--- | :--- |
| `Docs/CONTEXTO_CONVERSAO.md` *(se convertido)* | `CONV-xx` (Lacunas / pontos `[A validar]` descobertos na conversão de projeto existente) |
| `Docs/BRD.md` | `OBJ-xx` (Objetivos), `PER-xx` (Perfis), `RN-xx` (Regras de Negócio), `RES-xx` (Restrições), `PEN-xx` |
| `Docs/PRD.md` | `FLX-xx` (Fluxos), `TEL-xx` (Telas/Interfaces), `RF-xx` (Req. Funcionais), `CA-xx.x` (Critérios BDD), `RNF-xx` (Req. Não Funcionais Observáveis), `PEN-xx` |
| `Docs/TRD.md` | `RT-xx` (Req. Técnicos), `ADR-xx` (Decisões Arquiteturais), `DIR-xx` (Diretrizes de Uso da Stack), `COMP-xx` (Componentes), `ENT-xx` (Entidades), `INT-xx` (Integrações/APIs), `SEC-xx` (Controles Base de Segurança), `PEN-xx` |
| `Docs/PLANO_IMPLANTACAO.md` | `ETP-xx` (Etapas), `TP-xx.x` (Testes Preliminares), `RSK-xx` (Riscos), `LAP-xx` (Lapidações), `MEL-xx` (Melhorias Futuras), `ERR-xx` (Erros/Incidentes), `PEN-xx` |
| `Docs/auditorias/*.md` | `DOC-xx` (Achados Documentais), `TST-xx` (Qualidade de Testes), `BUG-xx` (Bugs Funcionais), `VUL-xx` (Vulnerabilidades/Riscos de Segurança), `UX-xx` (Achados de UX/Acessibilidade) |
| `Docs/STATUS.md` (consolidado) | Qualificar pendências com a origem para evitar colisões: `BRD/PEN-01`, `PRD/PEN-01`, `TRD/PEN-01`, `PLANO/PEN-01`, `CONV-01`, `QA/BUG-01`, `QA/VUL-01`, `QA/UX-01`, `QA/DOC-01`. |

---

## 4. Ciclo de Evolução Pós-MVP (`v2+`)

Somente após o MVP receber veredito **`Aprovado para Lançamento`** ou **`Aprovado com Ressalvas`** na Fase 3.3 (`/auditoria-qa`), o usuário pode abrir uma nova onda (`v2+`) a partir dos itens **`MEL-xx`** consolidados na Seção 7 do relatório de auditoria e no Backlog Pós-MVP:
1. Consultar o Chat Fixo (`/init-projeto`) para revisar os `MEL-xx` priorizados e definir o recorte da nova versão;
2. Reabrir o ciclo estruturado na menor fase impactada (`/spec-brd` se alterar regras/escopo de negócio, `/spec-prd` se alterar fluxos/telas/requisitos, `/spec-trd` se alterar arquitetura/stack, seguindo para `/plano-implantacao` → `/executar-etapa` → `/auditoria-qa`).

---

## 5. Catálogo de Skills do Projeto (`.agents/skills/`)

Carregue sempre a skill correspondente em `.agents/skills/<nome>/SKILL.md` antes de executar sua etapa:

| Fase | Skill / Comando | Papel (Persona) | Modelo de Chat | Artefato Principal |
| :--- | :--- | :--- | :--- | :--- |
| **1 + Contínuo** | [`init-projeto`](./.agents/skills/init-projeto/SKILL.md) (`/init-projeto`) | Consultor SDD / Torre de Controle | **Chat Fixo (separado)** | `README.md`, `Docs/STATUS.md` + Roteamento de Etapas |
| **1 (Existente)** | [`convert-projeto`](./.agents/skills/convert-projeto/SKILL.md) (`/convert-projeto`) | Analista de Descoberta (*Brownfield*) | Chat inicial de conversão | `Docs/CONTEXTO_CONVERSAO.md` + `Docs/sessoes/` + `Docs/STATUS.md` |
| **2.1** | [`spec-brd`](./.agents/skills/spec-brd/SKILL.md) (`/spec-brd`) | Analista de Negócios / Requisitos | Chat novo | `Docs/BRD.md` |
| **2.2** | [`spec-prd`](./.agents/skills/spec-prd/SKILL.md) (`/spec-prd`) | Product Owner (PO) | Chat novo | `Docs/PRD.md` |
| **2.3** | [`spec-trd`](./.agents/skills/spec-trd/SKILL.md) (`/spec-trd`) | Arquiteto / Analista de Sistemas | Chat novo | `Docs/TRD.md` |
| **3.1** | [`plano-implantacao`](./.agents/skills/plano-implantacao/SKILL.md) (`/plano-implantacao`) | Tech Lead Consultivo | Chat novo | `Docs/PLANO_IMPLANTACAO.md` |
| **3.2** | [`executar-etapa`](./.agents/skills/executar-etapa/SKILL.md) (`/executar-etapa`) | Desenvolvedor Sênior SDD | Chat novo (1 por `ETP-xx`) | Código + Testes em `./<nome-do-repositorio>/` + `PLANO_IMPLANTACAO.md` |
| **3.3** | [`auditoria-qa`](./.agents/skills/auditoria-qa/SKILL.md) (`/auditoria-qa`) | Auditor Independente (QA, Segurança e UX) | Chat novo (4 modos, incl. `Auditoria de Baseline`) | `Docs/auditorias/*.md` + novos testes em `./<nome-do-repositorio>/` |
| **Transversal** | [`encerrar`](./.agents/skills/encerrar/SKILL.md) (`/encerrar`) | Gestor de Memória | Fim do chat atual | `Docs/sessoes/YYYY-MM-DD_HHMM_sessao.md` + `Docs/STATUS.md` |
| **Transversal** | [`retomar`](./.agents/skills/retomar/SKILL.md) (`/retomar`) | Gestor de Contexto | Chat novo (mesma etapa) | Briefing de retomada seletiva |
