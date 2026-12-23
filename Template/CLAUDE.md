# CLAUDE.md — Instruções para Claude Code

Siga integralmente todas as regras permanentes, fronteiras de fase SDD, convenções de IDs e arquitetura de chats descritas em [AGENTS.md](./AGENTS.md).

## Diretrizes Rápidas de Operação
* **Fonte única de verdade:** [AGENTS.md](./AGENTS.md). Em caso de dúvida sobre fases, papéis ou portões de aprovação, consulte-o antes de agir.
* **Estado atual do projeto:** leia sempre [Docs/STATUS.md](./Docs/STATUS.md) para identificar fase, perfil (`Enxuto`/`Completo`), pendências e próximo passo.
* **Skills sob demanda:** as skills deste projeto ficam em `.agents/skills/<nome>/SKILL.md` (incluindo `init-projeto`, `convert-projeto`, `spec-brd`, `spec-prd`, `spec-trd`, `plano-implantacao`, `executar-etapa`, `auditoria-qa`, `encerrar` e `retomar`). Leia o `SKILL.md` correspondente (e seus arquivos em `resources/` sob demanda) sempre que o usuário acionar uma etapa.
* **Idioma:** Português (PT-BR).
