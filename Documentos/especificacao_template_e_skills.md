# Especificação do Template, Inicialização e Skills (Vibe Code Sensato — SDD)

Este documento define a arquitetura completa da pasta `Template/` (que será copiada para inicializar projetos futuros), as regras dos arquivos de contexto multi-harness, o modelo de **chats separados por etapa com Chat Fixo Consultor (`/init-projeto`)** e o catálogo de todas as 9 *skills* da metodologia descrita em [fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md](./fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md).

> **Regra de ouro:** Tudo o que estiver em `Template/` deve ser **100% genérico e reutilizável**. Nenhum documento sobre a criação deste template ou específico deste repositório deve ser salvo dentro de `Template/`.

---

## 1. Estrutura Alvo da Pasta `Template/`

Ao criar um novo projeto, o usuário copia o conteúdo de `Template/` para uma pasta vazia. A estrutura padrão consolidada é:

```text
Template/
├── AGENTS.md                                          # Fonte única de verdade: regras SDD, chats, IDs, v2+ e catálogo de skills
├── GEMINI.md                                          # Ponteiro curto para Antigravity / Gemini CLI
├── CLAUDE.md                                          # Ponteiro curto para Claude Code
├── README.md                                          # Esqueleto genérico preenchido durante o /init-projeto
├── .agents/
│   └── skills/                                        # Descoberta automática no Antigravity e Codex
│       ├── init-projeto/
│       │   ├── SKILL.md                               # Fase 1 + Contínuo: Setup e Torre de Controle (Chat Fixo Consultor)
│       │   └── resources/
│       │       └── modelos_consultoria_e_handoff.md   # Modelos de setup, painel de acompanhamento, checklists e v2+
│       ├── spec-brd/
│       │   ├── SKILL.md                               # Fase 2.1: Analista de Negócios — entrevista e geração do BRD
│       │   └── resources/
│       │       └── template_brd.md                    # Modelo base do Docs/BRD.md (carregado sob demanda)
│       ├── spec-prd/
│       │   ├── SKILL.md                               # Fase 2.2: Product Owner (PO) — entrevista, telas e geração do PRD
│       │   └── resources/
│       │       └── template_prd.md                    # Modelo base do Docs/PRD.md (carregado sob demanda)
│       ├── spec-trd/
│       │   ├── SKILL.md                               # Fase 2.3: Arquiteto / Analista de Sistemas — debate técnico e TRD
│       │   └── resources/
│       │       └── template_trd.md                    # Modelo base do Docs/TRD.md (carregado sob demanda)
│       ├── plano-implantacao/
│       │   ├── SKILL.md                               # Fase 3.1: Tech Lead — fatiamento MVP e testes preliminares
│       │   └── resources/
│       │       └── template_plano_implantacao.md      # Modelo vivo do Docs/PLANO_IMPLANTACAO.md (incl. Seção 13)
│       ├── executar-etapa/
│       │   ├── SKILL.md                               # Fase 3.2: Desenvolvedor Sênior — codificação etapa por etapa
│       │   └── resources/
│       │       └── modelos_interacao_etapa.md         # Micro-Plano (1 e 1B Pós-Auditoria), Entrega, Triagem e Git
│       ├── auditoria-qa/
│       │   ├── SKILL.md                               # Fase 3.3: Auditor Puro — QA, novos testes Red, Segurança e UX
│       │   └── resources/
│       │       ├── template_relatorio_auditoria.md    # Modelo do relatório Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md
│       │       └── modelos_interacao_auditoria.md     # Plano de Auditoria, Diagnóstico, Roteiro UX e Git Transparente
│       ├── encerrar/
│       │   └── SKILL.md                               # Transversal: Salvar estado em Docs/sessoes/ e Docs/STATUS.md
│       └── retomar/
│           └── SKILL.md                               # Transversal: Restaurar contexto em chat limpo (mesma etapa)
└── Docs/
    ├── STATUS.md                                      # Barramento vivo central entre o Chat Consultor e os chats especialistas
    ├── sessoes/                                       # Resumos gravados pelo /encerrar e lidos pelo /retomar
    │   └── .gitkeep
    └── auditorias/                                    # Relatórios de QA, segurança e UX (Fase 3.3)
        └── .gitkeep
```

---

## 2. Estratégia de Contexto Multi-Harness, Chats Separados e Integração

Para manter compatibilidade entre diferentes ferramentas (Antigravity, Claude Code, Codex, Cursor) **sem duplicar instruções**, **sem poluir a janela de contexto** e garantindo **separação de papéis**:

### 2.1. `AGENTS.md` (Fonte Única de Verdade)
Conciso e permanente em qualquer turno, estabelece:
1. **Princípio SDD:** nunca gerar código-fonte antes que os documentos da Fase 2 (`Docs/BRD.md`, `Docs/PRD.md` [ou dispensa formal nas Seções `8.4` e `13` do BRD], e `Docs/TRD.md`) estejam com status `Aprovado`.
2. **Ordem obrigatória das fases:** Setup (`init-projeto`) → Análise (`spec-brd` → `spec-prd` → `spec-trd`) → Implantação (`plano-implantacao` → `executar-etapa` → `auditoria-qa`) → Evolução (`v2+`).
3. **Arquitetura de Chats Separados + Chat Fixo Consultor:**
   * O chat onde `/init-projeto` é executado deve ser mantido **separado e fixo** como **Torre de Controle / Consultor** para acompanhar o progresso e consultar qual a próxima etapa.
   * Cada etapa especialista (e cada `ETP-xx` da Fase 3.2) roda em **um chat novo e limpo**.
   * **Regra de abertura otimizada:** ao mudar para uma **nova etapa concluída**, basta abrir um chat novo e chamar diretamente `/<proxima-skill>` (que já lê `Docs/STATUS.md` e os documentos aprovados necessários); ao **continuar a mesma etapa** em outro chat (conversa longa ou pausa), executar `/encerrar` antes e abrir o chat novo com `/retomar`.
4. **Convenção única de IDs sem colisões:**
   * `BRD`: `OBJ-xx`, `PER-xx`, `RN-xx`, `RES-xx`, `PEN-xx`;
   * `PRD`: `FLX-xx`, `TEL-xx`, `RF-xx`, `CA-xx.x`, `RNF-xx`, `PEN-xx`;
   * `TRD`: `RT-xx`, `ADR-xx`, `DIR-xx`, `COMP-xx`, `ENT-xx`, `INT-xx`, `SEC-xx` (controles base), `PEN-xx`;
   * `PLANO`: `ETP-xx`, `TP-xx.x`, `RSK-xx`, `LAP-xx`, `MEL-xx`, `ERR-xx`, `PEN-xx`;
   * `AUDITORIA QA`: `DOC-xx`, `TST-xx`, `BUG-xx`, **`VUL-xx`** (achados/vulnerabilidades de segurança — distinto de `SEC-xx` do TRD), `UX-xx`;
   * **`Docs/STATUS.md`:** pendências sempre qualificadas pela origem (`BRD/PEN-01`, `PRD/PEN-01`, `TRD/PEN-01`, `PLANO/PEN-01`).
5. **Disciplina de entrevista, segurança e Git transparente:** blocos de até 4 perguntas, sem teto fixo de rodadas, bloqueio por `PEN-xx` `Bloqueante`, zero segredos em código/docs, Git sempre sob consulta prévia transparente e idioma PT-BR.
6. **Ciclo de evolução `v2+`:** protocolo para priorizar `MEL-xx` pós-auditoria após a aprovação do MVP.
7. **Catálogo completo das 9 skills:** tabela mapeando Fase, Skill/Comando, Papel (Persona), Modelo de Chat e Artefato Principal.

### 2.2. `GEMINI.md` e `CLAUDE.md` (Ponteiros Finos)
* Ponteiros curtos (~10 linhas) instruindo o agente a seguir integralmente `AGENTS.md`, ler `Docs/STATUS.md` e carregar as skills sob demanda em `.agents/skills/<nome>/SKILL.md`.

### 2.3. `Docs/STATUS.md` (Barramento Vivo Central)
Arquivo estruturado em 7 seções padronizadas para leitura instantânea pelo Chat Fixo `/init-projeto` e pelo `/retomar`:
1. Metadados do projeto (Nome, Ideia em 1–2 frases, Perfil `Enxuto`/`Completo`, Data, Git, Fase Atual);
2. Mapa de Progresso das Fases (checklist `Fase 1` → `Fase 3.3` + `v2+`);
3. Tabela de Status dos Artefatos SDD (`README.md`, `BRD.md`, `PRD.md` [ou `Dispensado`], `TRD.md`, `PLANO_IMPLANTACAO.md`, `Docs/auditorias/`);
4. Estado de Execução e Qualidade da Fase 3 (Modo de Testes, `ETP-xx` ativa, última auditoria, Veredito Formal QA, testes `Red` abertos, contagem de `MEL-xx`);
5. Decisões-Chave Consolidadas;
6. Pendências e Bloqueios Abertos (com qualificação por origem: `BRD/PEN-01`, `BUG-xx`, `VUL-xx`);
7. Última Sessão Salva (`Docs/sessoes/`) + **Próxima Ação e Próximo Comando Pronto**.

---

## 3. Padrão Técnico e Segurança das Skills

### 3.1. Formato do `SKILL.md`
Cada skill reside em `.agents/skills/<nome-em-kebab-case>/SKILL.md` e começa obrigatoriamente com *frontmatter* YAML com **`description:` em linha única** (padrão validado para descoberta nativa no menu `/`):

```yaml
---
name: nome-da-skill
description: Descrição clara em linha única indicando o papel, o que a skill faz e quando deve ser acionada na metodologia SDD.
---
```

### 3.2. Divulgação Progressiva (*Progressive Disclosure*)
* Manter o `SKILL.md` enxuto e focado no procedimento passo a passo (idealmente até ~150 linhas).
* Mover modelos longos de documentos e templates de interação para `resources/` dentro da própria skill, lidos somente sob demanda no momento da geração ou comunicação.

### 3.3. Diretriz de Validação de Segurança de Skills
Ao adicionar ou revisar skills no template ou em projetos derivados, verificar:
- [ ] A skill não instrui envio de código, `.env`, credenciais ou segredos para serviços externos.
- [ ] A skill não executa comandos destrutivos (`rm -rf`, `git reset --hard`, alterações fora do workspace) nem operações Git sem consulta prévia transparente.
- [ ] Scripts auxiliares em `scripts/` (se existirem) foram revisados manualmente antes de serem incluídos.
- [ ] A skill respeita as fronteiras de fase e a separação de papéis do SDD (ex.: consultor não codifica; auditor nunca altera código de produção).

---

## 4. Fluxo Ponta a Ponta (Chat Fixo Consultor × Chats Especialistas × Artefatos)

```mermaid
flowchart TD
    Hub["Chat Fixo (Separado): /init-projeto — Consultor & Torre de Controle"]
    Hub -. "Consulta Docs/STATUS.md e entrega comando pronto" .-> BRD
    Hub -. "Acompanha progresso e entrega comando pronto" .-> Plan
    Hub -. "Orienta retorno pós-auditoria ou ciclo v2+" .-> Audit

    Start["Novo Projeto (Cópia de Template/)"] --> Hub
    Hub -- "Fase 1 concluída -> Abrir chat novo" --> BRD["Chat Novo (2.1): /spec-brd -> Docs/BRD.md"]
    BRD --> Decision{"Perfil / Complexidade"}
    Decision -- "Padrão (Completo ou Enxuto)" --> PRD["Chat Novo (2.2): /spec-prd -> Docs/PRD.md"]
    Decision -- "Enxuto simples (Dispensa formal BRD §§8.4 e 13)" --> TRD["Chat Novo (2.3): /spec-trd -> Docs/TRD.md"]
    PRD --> TRD
    TRD --> Plan["Chat Novo (3.1): /plano-implantacao -> Docs/PLANO_IMPLANTACAO.md"]
    Plan --> Exec["Chat Novo por ETP-xx (3.2): /executar-etapa"]
    Exec --> More{"Mais etapas?"}
    More -- "Sim (novo chat)" --> Exec
    More -- "MVP Concluído" --> Audit["Chat Novo (3.3): /auditoria-qa -> Docs/auditorias/"]
    Audit -- "Reprovado (Caminho B Híbrido)" --> Exec
    Audit -- "Aprovado + MEL-xx" --> V2["Ciclo v2+ (Consultor /init-projeto)"]

    Mem1["Transversal: /encerrar"] -. "Salva Docs/sessoes/ e atualiza Docs/STATUS.md" .-> Mem2["Transversal: /retomar (mesma etapa em novo chat)"]
```

---

## 5. Especificação das Skills de Inicialização, Análise e Contexto

### 5.1. `init-projeto` — Setup e Torre de Controle Consultiva (Fase 1 + Contínuo)
* **Papel (Persona):** Consultor SDD / Torre de Controle do Projeto (mantido em **chat separado e fixo**).
* **Acionamento:** `/init-projeto` na inicialização ou a qualquer momento no chat fixo para consultar andamento, tirar dúvidas de metodologia e descobrir a próxima etapa.
* **Recursos sob demanda:** `resources/modelos_consultoria_e_handoff.md`.
* **Modo 1 — Setup e Inicialização (1ª execução):**
  1. Auditar integridade do template (`AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, `README.md`, `Docs/STATUS.md`, `Docs/sessoes/`, `Docs/auditorias/` e todas as 9 skills em `.agents/skills/`) e checar estado de Git sem modificar nada.
  2. Conduzir entrevista curta de setup (1 bloco de 4 perguntas: nome, ideia em 1–2 frases, perfil `Enxuto`/`Completo`, Git inicial).
  3. Personalizar `README.md` e `Docs/STATUS.md` (e inicializar Git/`.gitignore` apenas se autorizado após mostrar os comandos exatos).
  4. **Sugerir explicitamente ao usuário deixar este chat separado/fixo** como Torre de Controle e entregar o Checklist de Prontidão + Comando Pronto (`/spec-brd`) para abrir o primeiro chat especialista.
* **Modo 2 — Consultor Contínuo e Roteamento (retornos ao chat fixo):**
  1. **Sempre reler o estado em disco:** `Docs/STATUS.md`, cabeçalhos reais de `BRD.md`, `PRD.md`, `TRD.md`, `PLANO_IMPLANTACAO.md` (detectando dessincronizações), última sessão em `Docs/sessoes/` e último relatório em `Docs/auditorias/`.
  2. Apresentar o **Painel de Acompanhamento** (progresso das fases, bloqueios `BRD/PEN-xx`, testes `Red`, fila `MEL-xx`), responder dúvidas sobre o SDD e aplicar a árvore de decisão para indicar a próxima etapa exata (incluindo retorno pós-auditoria ou abertura do ciclo `v2+`).
  3. Entregar o **Checklist de Prontidão + Comando Pronto** para o usuário abrir um **chat novo e limpo** com a skill especialista correspondente.
* **Restrições:** nunca invadir o trabalho das skills especialistas (sem entrevista profunda de BRD/PRD/TRD, sem codificação e sem auditoria de código dentro do chat fixo).

### 5.2. `spec-brd` — Levantamento de Negócio (Fase 2.1)
* **Papel:** Analista de Negócios / Analista de Requisitos.
* **Especificação completa:** [especificacao_brd.md](./especificacao_brd.md).
* **Resumo:** lê `Docs/STATUS.md`, conduz entrevista investigativa sem teto de rodadas (5 categorias de `RN-xx` com exceções, sem tecnologia), carrega `resources/template_brd.md`, gera `Docs/BRD.md`, aplica portão de bloqueio (`PEN-xx` `Bloqueante` = 0) e define com o usuário se segue para `spec-prd` ou dispensa formal do PRD (no Enxuto, preenchendo as **Seções `8.4` e `13` do `Docs/BRD.md`** e registrando em `Docs/STATUS.md`). Ao aprovar, orienta `/encerrar` e abertura de novo chat com a próxima skill.

### 5.3. `spec-prd` — Especificação de Produto (Fase 2.2)
* **Papel:** Product Owner (PO) / Product Manager consultivo.
* **Especificação completa:** [especificacao_prd.md](./especificacao_prd.md).
* **Resumo:** bloqueio rígido sem `Docs/BRD.md` aprovado, leitura abrangente dos documentos existentes, entrevista obrigatória sem teto de rodadas, recorte `MVP (Essencial)` vs. `Pós-MVP`, Mapa de Telas (`TEL-xx` + Mermaid), critérios BDD (`CA-xx.x` sucesso + erro) e `RNF-xx` observáveis. Gera `Docs/PRD.md` via `resources/template_prd.md`, sincroniza eventuais impactos com `BRD.md` e orienta `/encerrar` + novo chat com `/spec-trd`.

### 5.4. `spec-trd` — Especificação Técnica (Fase 2.3)
* **Papel:** Arquiteto de Software / Analista de Sistemas.
* **Especificação completa:** [especificacao_trd.md](./especificacao_trd.md).
* **Resumo:** bloqueio rígido sem BRD e PRD aprovados (ou dispensa formal), leitura abrangente + Diagnóstico Técnico Inicial, entrevista e debate tecnológico em 2 camadas ("quais" `ADR-xx` e "como usar" `DIR-xx`), tradução `RNF-xx → RT-xx`, linha de base de segurança (`SEC-xx`) preservando *hardening* para a Fase 3.3, geração de `Docs/TRD.md` via `resources/template_trd.md` e encaminhamento via `/encerrar` + novo chat com `/plano-implantacao`.

### 5.5. `encerrar` — Compactação e Salvamento de Contexto (Transversal)
* **Papel:** Gestor de Memória.
* **Resumo:** grava resumo estruturado em `Docs/sessoes/YYYY-MM-DD_HHMM_sessao.md` (sem segredos e sem editar código), atualiza `Docs/STATUS.md` (incluindo mapa de fases, pendências qualificadas por origem e Próximo Comando Pronto) e orienta o usuário a abrir um chat novo limpo (com `/retomar` se for continuar a mesma etapa, ou diretamente com `/<proxima-skill>` se for avançar de etapa).

### 5.6. `retomar` — Restauração de Contexto em Sessão Limpa (Transversal)
* **Papel:** Gestor de Contexto.
* **Resumo:** ideal para **continuar a mesma etapa em um chat novo e limpo**. Lê `Docs/STATUS.md`, apenas o último arquivo de `Docs/sessoes/` e somente os documentos-base necessários à fase atual, apresentando um Briefing de Retomada curto (10–12 linhas) antes de agir.

---

## 6. Especificação das Skills da Fase 3 (Implantação, Execução e Auditoria QA)

Todas as 3 skills da Fase 3 possuem especificação aprovada e já estão materializadas em `Template/.agents/skills/`:

| Skill | Fase | Papel (Persona) | Especificação Completa | Recursos (`resources/`) | Artefato Principal |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`plano-implantacao`** | 3.1 | Tech Lead Consultivo | [especificacao_plano_implantacao.md](./especificacao_plano_implantacao.md) | `template_plano_implantacao.md` | `Docs/PLANO_IMPLANTACAO.md` (etapas `ETP-xx`, `TP-xx.x` Modo A/B, `LAP`/`MEL`, Seção 13 `CHANGELOG`/`ERR-xx`) |
| **`executar-etapa`** | 3.2 | Desenvolvedor Sênior SDD | [especificacao_executar_etapa.md](./especificacao_executar_etapa.md) | `modelos_interacao_etapa.md` (incl. Modelo 1B Pós-Auditoria) | Código-fonte + Testes (`ETP-xx` ou correção pontual QA) + atualização de `PLANO_IMPLANTACAO.md` e `STATUS.md` |
| **`auditoria-qa`** | 3.3 | Auditor Puro Independente (QA, Segurança e UX) | [especificacao_auditoria_qa.md](./especificacao_auditoria_qa.md) | `template_relatorio_auditoria.md` + `modelos_interacao_auditoria.md` | `Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md` (`DOC`/`TST`/`BUG`/`VUL`/`UX`, testes `Red`, Veredito, `MEL-xx`) + `Docs/STATUS.md` |

---

## 7. Checklist de Materialização e Validação Final (*Dry Run*) do `Template/`

- [x] Estrutura `Template/.agents/skills/` (9 skills completas com `description:` em linha única no YAML) e `Template/Docs/{sessoes,auditorias}/.gitkeep` criadas.
- [x] Arquivos raiz multi-harness (`AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, `README.md`) e barramento vivo `Docs/STATUS.md` criados.
- [x] Todos os templates de etapa e modelos de interação criados sob demanda em `resources/`.
- [x] Integrações entre etapas sincronizadas (Chat Fixo `/init-projeto`, chat novo por etapa, `SEC-xx` vs. `VUL-xx`, `PEN-xx` qualificados, Modelo 1B Pós-Auditoria e ciclo `v2+`).
- [x] Validação automatizada (*dry run*) confirmando 9/9 skills válidas, zero vazamentos de `Documentos/`/`especificacao_` dentro de `Template/`, zero referências obsoletas (`revisao-seguranca-ux` ou colisão `SEC-xx` em achados de auditoria) e integridade de links internos.
