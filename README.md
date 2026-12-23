![Template SDD — Vibe Code Sensato](./assets/banner-sdd.jpg)

# Template SDD — Vibe Code Sensato

> Metodologia estruturada e template pronto para uso de **SDD (*Specification-Driven Development*)** com agentes de IA — projetado para criar sistemas com disciplina de engenharia, separação de papéis e controle de contexto, sem abrir mão da agilidade.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

---

## O que é este projeto?

Em vez de tentar gerar uma aplicação inteira em um único prompt genérico (onde a IA alucina regras, perde o foco e acumula dívida técnica), o **Vibe Code Sensato (SDD)** divide o ciclo de desenvolvimento em **etapas especializadas e sequenciais**, com portões de aprovação explícitos e **chats separados por papel**:

1. **Contexto padronizado multi-harness e isolamento Git:** `AGENTS.md` como fonte única de verdade, com ponteiros curtos em `GEMINI.md` e `CLAUDE.md`, skills padronizadas em `.agents/skills/` e todo o código-fonte + `.git/` da aplicação isolados dentro de `./<nome-do-repositorio>/` (mantendo `Docs/` e `.agents/` fora do repositório de código).
2. **Especificação antes do código:** entrevistas investigativas estruturadas para fechar negócio (`BRD`), produto (`PRD`) e arquitetura/stack (`TRD`) antes de gerar qualquer linha de código de aplicação.
3. **Execução incremental + Auditoria independente:** fatiamento em etapas verticais de MVP, codificação com testes por etapa e auditoria independente de QA, testes, segurança e UX antes do lançamento.
4. **Torre de Controle, Conversão *Brownfield* e gestão de memória:** um chat fixo consultor (`/init-projeto`) conectado ao painel vivo `Docs/STATUS.md`, uma skill dedicada para converter projetos já existentes de forma não-destrutiva (`/convert-projeto`), e os comandos transversais `/encerrar` e `/retomar` para preservar contexto entre sessões.

---

## Fluxo Ponta a Ponta

```mermaid
flowchart TD
    Start["Novo Projeto (Cópia de Template/)"] --> Hub["Chat Fixo: /init-projeto — Consultor e Torre de Controle"]
    StartOld["Projeto Existente (Sem SDD)"] --> Conv["Fase 1: /convert-projeto -> Docs/CONTEXTO_CONVERSAO.md + Docs/sessoes/"]
    Conv -. "Acompanhamento contínuo" .-> Hub
    Conv -- "Dossiê pronto" --> BRD
    Hub -. "Consulta Docs/STATUS.md e gera comando pronto" .-> BRD
    Hub -. "Acompanha progresso e valida prontidão" .-> Plan
    Hub -. "Orienta pós-auditoria e ciclo v2+" .-> Audit

    Hub -- "Fase 1 concluída" --> BRD["Fase 2.1: /spec-brd -> Docs/BRD.md"]
    BRD --> Decision{"Perfil e Complexidade"}
    Decision -- "Padrão (Completo ou Enxuto)" --> PRD["Fase 2.2: /spec-prd -> Docs/PRD.md"]
    Decision -- "Enxuto simples (Dispensa formal)" --> TRD["Fase 2.3: /spec-trd -> Docs/TRD.md"]
    PRD --> TRD
    TRD --> Plan["Fase 3.1: /plano-implantacao -> Docs/PLANO_IMPLANTACAO.md"]
    Plan --> Exec["Fase 3.2: /executar-etapa (1 chat por ETP-xx)"]
    Exec --> More{"Mais etapas?"}
    More -- "Sim (novo chat)" --> Exec
    More -- "MVP concluído" --> Audit["Fase 3.3: /auditoria-qa -> Docs/auditorias/"]
    Audit -- "Reprovado (correções)" --> Exec
    Audit -- "Aprovado + MEL-xx" --> V2["Ciclo v2+ via /init-projeto"]

    Enc["Transversal: /encerrar"] -. "Salva Docs/sessoes/ e Docs/STATUS.md" .-> Ret["Transversal: /retomar (mesma etapa)"]
```

---

## Estrutura do Repositório

O repositório mantém separação estrita entre o pacote reutilizável e a documentação que o originou:

```text
.
├── Template/                          # Pacote 100% genérico para copiar para novos projetos
│   ├── AGENTS.md                      # Fonte única de verdade (regras SDD, IDs, chats e skills)
│   ├── GEMINI.md                      # Ponteiro fino para Antigravity / Gemini CLI
│   ├── CLAUDE.md                      # Ponteiro fino para Claude Code
│   ├── README.md                      # Esqueleto de README preenchido no /init-projeto
│   ├── .agents/skills/                # 10 skills SDD (YAML em linha única + resources sob demanda)
│   └── Docs/
│       ├── STATUS.md                  # Barramento vivo central entre chats
│       ├── auditorias/.gitkeep        # Relatórios da Fase 3.3 (/auditoria-qa)
│       └── sessoes/.gitkeep           # Resumos de contexto (/encerrar e /retomar)
├── Documentos/                        # Metodologia completa e especificações deste projeto
│   ├── fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md
│   ├── especificacao_brd.md
│   ├── especificacao_prd.md
│   ├── especificacao_trd.md
│   ├── especificacao_plano_implantacao.md
│   ├── especificacao_executar_etapa.md
│   ├── especificacao_auditoria_qa.md
│   ├── especificacao_template_e_skills.md
│   ├── STATUS.md                      # Painel de status da construção do template
│   └── sessoes/                       # Histórico aberto das sessões de design e validação
├── .agents/skills/                    # Skills locais (encerrar e retomar) usadas neste repo
├── assets/
│   └── banner-sdd.jpg                 # Banner ilustrativo do cabeçalho deste README
├── .gitattributes
├── .gitignore
├── LICENSE
└── README.md
```

---

## Como Usar em um Projeto (Novo ou Existente)

### 1. Copie o conteúdo de `Template/` para a pasta do projeto

> **Importante:** certifique-se de copiar também a pasta oculta `.agents/` que fica dentro de `Template/`. Se estiver convertendo um **projeto já existente**, **não sobrescreva** o seu `README.md` atual (copie `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, `.agents/` e `Docs/`).

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Path "C:\caminho\meu-novo-projeto" -Force | Out-Null
Get-ChildItem -Path ".\Template" -Force | Copy-Item -Destination "C:\caminho\meu-novo-projeto" -Recurse -Force
```

**Linux / macOS (Bash/Zsh):**
```bash
mkdir -p /caminho/meu-novo-projeto
cp -R ./Template/. /caminho/meu-novo-projeto/
```

### 2. Inicie pela Fase 1 (`/init-projeto` ou `/convert-projeto`)

* **Projeto novo:** no primeiro chat, execute `/init-projeto`. A skill validará a estrutura e as 10 skills, definirá o perfil (**Enxuto** ou **Completo**) e o nome previsto da subpasta isolada de código (`./<nome-do-repositorio>/`, onde o `git init` será criado na `ETP-00`), e personalizará `README.md` e `Docs/STATUS.md`.
* **Projeto já existente (sem estrutura SDD):** no primeiro chat, execute `/convert-projeto`. A skill fará a varredura não-destrutiva do código, da documentação antiga e da localização real do `.git/`, gravará o dossiê `Docs/CONTEXTO_CONVERSAO.md` + registro em `Docs/sessoes/` + `Docs/STATUS.md` para que as demais skills criem/convertam `BRD`, `PRD`, `TRD`, `PLANO_IMPLANTACAO` e `Auditoria` em modo engenharia reversa assistida.
* **Mantenha um chat fixo separado com `/init-projeto`** durante todo o projeto: volte a ele sempre que quiser consultar progresso, pendências ou receber o comando pronto para a próxima etapa.

### 3. Execute cada etapa especialista em um chat novo e limpo

* Ao avançar para uma **nova etapa desbloqueada**, abra um chat novo e acione diretamente a próxima skill (`/spec-brd`, `/spec-prd`, `/spec-trd`, `/plano-implantacao`, `/executar-etapa` ou `/auditoria-qa`).
* Ao finalizar uma conversa ou quando o chat ficar longo, execute `/encerrar` para gravar o resumo em `Docs/sessoes/` e atualizar `Docs/STATUS.md`.
* Para **continuar a mesma etapa** em outro chat limpo, comece o novo chat com `/retomar`.

---

## Catálogo das 10 Skills do `Template/`

| Fase | Comando / Skill | Persona | Modelo de Chat | Artefato Principal |
| :--- | :--- | :--- | :--- | :--- |
| **1 + Contínuo** | [`/init-projeto`](./Template/.agents/skills/init-projeto/SKILL.md) | Consultor SDD / Torre de Controle | **Chat Fixo (separado)** | `README.md`, `Docs/STATUS.md` e roteamento |
| **1 (Existente)** | [`/convert-projeto`](./Template/.agents/skills/convert-projeto/SKILL.md) | Analista de Descoberta (*Brownfield*) | Chat inicial de conversão | `Docs/CONTEXTO_CONVERSAO.md` + `Docs/sessoes/` + `Docs/STATUS.md` |
| **2.1** | [`/spec-brd`](./Template/.agents/skills/spec-brd/SKILL.md) | Analista de Negócios / Requisitos | Chat novo | `Docs/BRD.md` |
| **2.2** | [`/spec-prd`](./Template/.agents/skills/spec-prd/SKILL.md) | Product Owner (PO) | Chat novo | `Docs/PRD.md` |
| **2.3** | [`/spec-trd`](./Template/.agents/skills/spec-trd/SKILL.md) | Arquiteto / Analista de Sistemas | Chat novo | `Docs/TRD.md` |
| **3.1** | [`/plano-implantacao`](./Template/.agents/skills/plano-implantacao/SKILL.md) | Tech Lead Consultivo | Chat novo | `Docs/PLANO_IMPLANTACAO.md` |
| **3.2** | [`/executar-etapa`](./Template/.agents/skills/executar-etapa/SKILL.md) | Desenvolvedor Sênior SDD | Chat novo (1 por `ETP-xx`) | Código e testes em `./<nome-do-repositorio>/` + `Docs/PLANO_IMPLANTACAO.md` |
| **3.3** | [`/auditoria-qa`](./Template/.agents/skills/auditoria-qa/SKILL.md) | Auditor Independente (QA, Segurança e UX) | Chat novo (4 modos, incl. `Auditoria de Baseline`) | `Docs/auditorias/*.md` + novos testes em `./<nome-do-repositorio>/` |
| **Transversal** | [`/encerrar`](./Template/.agents/skills/encerrar/SKILL.md) | Gestor de Memória | Fim do chat atual | `Docs/sessoes/*.md` + `Docs/STATUS.md` |
| **Transversal** | [`/retomar`](./Template/.agents/skills/retomar/SKILL.md) | Gestor de Contexto | Chat novo (mesma etapa) | Briefing seletivo de retomada |

---

## Compatibilidade Multi-Harness

* **Antigravity e Codex:** descobrem automaticamente `.agents/skills/<nome>/SKILL.md` e leem `AGENTS.md` / `GEMINI.md`.
* **Gemini CLI:** lê `GEMINI.md` (ponteiro para `AGENTS.md`) e carrega as skills em `.agents/skills/`.
* **Claude Code:** lê `CLAUDE.md` (ponteiro para `AGENTS.md`) e carrega as skills em `.agents/skills/`.
* **Cursor e outros agentes compatíveis com `AGENTS.md`:** seguem `AGENTS.md` como fonte única de regras e consultam os `SKILL.md` sob demanda.

---

## Documentação da Metodologia (`Documentos/`)

Para entender as decisões de engenharia, regras de entrevista, portões de bloqueio, rastreabilidade de IDs e modelos por fase, consulte os documentos de especificação:

| Documento | Conteúdo |
| :--- | :--- |
| [fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md](./Documentos/fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md) | Visão geral da metodologia Vibe Code Sensato (SDD) |
| [especificacao_brd.md](./Documentos/especificacao_brd.md) | Regras de entrevista, perfis e geração do BRD (Fase 2.1) |
| [especificacao_prd.md](./Documentos/especificacao_prd.md) | Regras de PO, jornadas, telas, MVP e critérios BDD (Fase 2.2) |
| [especificacao_trd.md](./Documentos/especificacao_trd.md) | Debate tecnológico em 2 camadas, `ADR`/`DIR` e segurança base (Fase 2.3) |
| [especificacao_plano_implantacao.md](./Documentos/especificacao_plano_implantacao.md) | Fatiamento de MVP, testes preliminares (`Modo A`/`Modo B`), `LAP`/`MEL` e `CHANGELOG` (Fase 3.1) |
| [especificacao_executar_etapa.md](./Documentos/especificacao_executar_etapa.md) | Execução iterativa, Micro-Plano, TDD, triagem e Git transparente (Fase 3.2) |
| [especificacao_auditoria_qa.md](./Documentos/especificacao_auditoria_qa.md) | Auditoria independente de QA, testes `Red`, segurança (`VUL-xx`) e UX (Fase 3.3) |
| [especificacao_template_e_skills.md](./Documentos/especificacao_template_e_skills.md) | Arquitetura do `Template/`, Torre de Controle (`init-projeto`), conversão (`convert-projeto`) e catálogo das 10 skills |
| [STATUS.md](./Documentos/STATUS.md) | Histórico de decisões consolidadas e status da construção do template |

---

## Inspiração e Créditos

A construção desta metodologia e deste template foi inspirada no **Professor Gustavo Guanabara** e nos ensinamentos compartilhados na sua live sobre desenvolvimento estruturado com IA:

* **Live de inspiração:** [Assista no YouTube — Live do Professor Gustavo Guanabara](https://www.youtube.com/watch?v=fQgaISS2xMk)

---

## Licença

Distribuído sob a licença **MIT**. Consulte o arquivo [LICENSE](./LICENSE) para mais detalhes.
