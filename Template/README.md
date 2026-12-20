# [Nome do Projeto]

> *[Descrição curta em 1 a 2 frases do propósito do projeto — preenchida durante o `/init-projeto`.]*

* **Perfil SDD:** `Enxuto` | `Completo` *(a definir no `/init-projeto`)*
* **Status Atual:** Aguardando inicialização (`/init-projeto`) — acompanhe o progresso em [Docs/STATUS.md](./Docs/STATUS.md)

---

## Como Operar Este Projeto (Metodologia SDD / Vibe Code Sensato)

Este repositório utiliza **SDD (*Specification-Driven Development*)** com **papéis especializados em chats separados**:

1. **Mantenha um chat fixo para `/init-projeto` (Torre de Controle):**
   * Na primeira execução, `/init-projeto` valida o ambiente, personaliza este `README.md` e `Docs/STATUS.md` e verifica o catálogo de skills.
   * Guarde esse chat separado durante todo o projeto: volte a ele sempre que quiser consultar o andamento, tirar dúvidas de processo ou receber o comando pronto para abrir o próximo chat.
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
| **BRD** | Objetivos, perfis, escopo e regras de negócio | `Docs/BRD.md` *(gerado via `/spec-brd`)* |
| **PRD** | Jornadas, mapa de telas, MVP e critérios BDD | `Docs/PRD.md` *(gerado via `/spec-prd`)* |
| **TRD** | Arquitetura, stack, diretrizes e segurança base | `Docs/TRD.md` *(gerado via `/spec-trd`)* |
| **Plano de Implantação** | Etapas `ETP-xx`, testes `TP-xx.x`, `LAP`/`MEL` e `CHANGELOG` | `Docs/PLANO_IMPLANTACAO.md` *(gerado via `/plano-implantacao`)* |
| **Auditorias de QA** | Relatórios de QA, testes, segurança e UX | [Docs/auditorias/](./Docs/auditorias/) |
| **Histórico de Sessões** | Resumos gravados pelo `/encerrar` | [Docs/sessoes/](./Docs/sessoes/) |

---

## Execução Local e Testes

*(Esta seção será preenchida durante a Fase 3 / `ETP-00` conforme definido em `Docs/TRD.md`.)*

```text
# Comandos de instalação, execução e testes serão documentados aqui após a ETP-00.
```
