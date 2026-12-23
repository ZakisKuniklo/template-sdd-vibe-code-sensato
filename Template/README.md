# [Nome do Projeto]

> *[Descrição curta em 1 a 2 frases do propósito do projeto — preenchida durante o `/init-projeto`.]*

* **Perfil SDD:** `Enxuto` | `Completo` *(a definir no `/init-projeto` ou `/convert-projeto`)*
* **Repositório de Código (Isolado):** `[./<nome-do-repositorio>/ — a definir no /init-projeto ou /spec-trd]` *(código-fonte, testes e `.git/` da aplicação ficam isolados nessa subpasta, fora de `Docs/` e `.agents/`)*
* **Status Atual:** Aguardando inicialização (`/init-projeto` ou `/convert-projeto`) — acompanhe o progresso em [Docs/STATUS.md](./Docs/STATUS.md)

---

## Como Operar Este Projeto (Metodologia SDD / Vibe Code Sensato)

Este repositório utiliza **SDD (*Specification-Driven Development*)** com **papéis especializados em chats separados**:

1. **Inicialize o projeto (novo ou existente) e mantenha um chat fixo para `/init-projeto` (Torre de Controle):**
   * **Projeto novo:** execute `/init-projeto` para validar o ambiente, personalizar este `README.md` e `Docs/STATUS.md` e verificar o catálogo de skills.
   * **Projeto já existente (sem estrutura SDD):** execute `/convert-projeto` para varrer código e documentação de forma não-destrutiva e gerar `Docs/CONTEXTO_CONVERSAO.md` + histórico antes de criar/converter os documentos oficiais.
   * Guarde um chat separado com `/init-projeto` durante todo o projeto: volte a ele sempre que quiser consultar o andamento, tirar dúvidas de processo ou receber o comando pronto para abrir o próximo chat.
2. **Abra um chat novo e limpo para cada etapa especialista:**
   * **Fase 2.1 — Negócio:** `/spec-brd` *(Analista de Negócios)* → gera `Docs/BRD.md`
   * **Fase 2.2 — Produto:** `/spec-prd` *(Product Owner)* → gera `Docs/PRD.md` *(dispensável apenas em projetos Enxutos simples com registro formal)*
   * **Fase 2.3 — Técnico:** `/spec-trd` *(Arquiteto / Analista de Sistemas)* → gera `Docs/TRD.md`
   * **Fase 3.1 — Planejamento:** `/plano-implantacao` *(Tech Lead)* → gera `Docs/PLANO_IMPLANTACAO.md`
   * **Fase 3.2 — Implementação:** `/executar-etapa` *(Desenvolvedor Sênior)* → 1 chat por etapa `ETP-xx`
   * **Fase 3.3 — Auditoria:** `/auditoria-qa` *(Auditor Independente QA, Segurança e UX)* → gera relatório em `Docs/auditorias/`
3. **Gestão de memória entre sessões:** use `/encerrar` ao finalizar uma etapa (ou quando o chat ficar longo) e `/retomar` se precisar continuar a **mesma etapa** em um novo chat limpo.

---

## Documentação do Projeto (`Docs/`)

| Documento | Finalidade | Caminho |
| :--- | :--- | :--- |
| **Painel de Status** | Fase atual, artefatos, bloqueios e próximo passo | [Docs/STATUS.md](./Docs/STATUS.md) |
| **Contexto de Conversão** | Dossiê de descoberta de projetos pré-existentes *(se aplicável)* | `Docs/CONTEXTO_CONVERSAO.md` *(gerado via `/convert-projeto`)* |
| **BRD** | Objetivos, perfis, escopo e regras de negócio | `Docs/BRD.md` *(gerado via `/spec-brd`)* |
| **PRD** | Jornadas, mapa de telas, MVP e critérios BDD | `Docs/PRD.md` *(gerado via `/spec-prd`)* |
| **TRD** | Arquitetura, stack, diretrizes e segurança base | `Docs/TRD.md` *(gerado via `/spec-trd`)* |
| **Plano de Implantação** | Etapas `ETP-xx`, testes `TP-xx.x`, `LAP`/`MEL` e `CHANGELOG` | `Docs/PLANO_IMPLANTACAO.md` *(gerado via `/plano-implantacao`)* |
| **Auditorias de QA** | Relatórios de QA, testes, segurança e UX | [Docs/auditorias/](./Docs/auditorias/) |
| **Histórico de Sessões** | Resumos gravados pelo `/encerrar` | [Docs/sessoes/](./Docs/sessoes/) |

---

## Repositório de Código, Execução Local e Testes

Na metodologia SDD, este `README.md` na raiz orienta o **workspace de governança e documentação** (`Docs/`, `.agents/`, `AGENTS.md`). Todo o **código-fonte, testes, `.gitignore`, `README.md` técnico e repositório Git (`.git/`)** da aplicação ficam isolados na subpasta dedicada **`./<nome-do-repositorio>/`** definida no `Docs/TRD.md` e criada na `ETP-00` *(salvo exceção não-destrutiva registrada no TRD em projetos legados convertidos)*.

* **Documentação técnica, instalação, execução e testes da aplicação:** consulte `./<nome-do-repositorio>/README.md` (criado e mantido a partir da `ETP-00`).
