# STATUS — Projeto Template SDD (Vibe Code Sensato)

* **Última atualização:** 2026-12-20 15:35
* **Fase Atual:** Construção do `Template/` concluída e validada (*dry run* com 0 erros) — pronto para revisão final / uso em projetos reais
* **Última Sessão Salva:** [2026-12-20_1535_sessao.md](./sessoes/2026-12-20_1535_sessao.md)

---

## 1. Decisões Arquiteturais Consolidadas

* **Separação rígida de pastas:** `Documentos/` armazena a metodologia e o controle deste projeto; `Template/` será copiado para novos projetos e deve conter **apenas** arquivos e skills genéricos.
* **Relação BRD → PRD → TRD:** 3 documentos separados e sequenciais, com PRD opcional/enxuto em projetos simples (dispensa registrada formalmente na Seção 13 do BRD e no `STATUS.md`, precedida por rodada curta de verificação de fluxo/entradas/saídas na Seção `8.4`).
* **Entrevista investigativa sem teto de rodadas (BRD, PRD, TRD e Plano de Implantação):** sem limite fixo de rodadas em Enxuto/Completo (blocos de até 4 perguntas, gatilhos obrigatórios de *follow-up*, e bloqueio de aprovação se houver `PEN-xx` `Bloqueante` aberto). No BRD: 5 categorias de regras de negócio com exceções. No PRD: atuação ativa de Product Owner (ponte BRD → TRD), leitura de todos os documentos já existentes, bloqueio rígido sem BRD aprovado, sincronização obrigatória com o BRD em mudanças de escopo/regra, Mapa de Telas (`TEL-xx`) com diagrama Mermaid em ambos os perfis, `CA-xx.x` em BDD (sucesso + erro) e `RNF-xx` restritos à experiência observável. No TRD: bloqueio rígido sem BRD/PRD aprovados (salvo dispensa formal), leitura abrangente + Diagnóstico Técnico Inicial, perguntas sempre obrigatórias, debate tecnológico em 2 camadas ("quais" tecnologias e "como" utilizá-las com seção `DIR-xx` obrigatória em ambos os perfis), abordagem didática com proposta pronta para aprovação quando o usuário for menos técnico, consumo explícito dos insumos do PRD (`RNF-xx → RT-xx`, `TEL-xx`/`FLX-xx`, recorte `MVP (Essencial)` sem antecipar `Pós-MVP` e `CA-xx.x` BDD), sincronização formal com BRD/PRD na aprovação, e segurança restrita à linha de base estrutural (foco aprofundado em segurança após a primeira versão funcional, na Fase 3.3). No Plano de Implantação (Fase 3.1): atuação como Tech Lead consultivo, bloqueio rígido exigindo BRD/PRD (ou dispensa)/TRD aprovados, fatiamento em mínimo funcional por etapa (`ETP-00` fundação + fatias verticais dimensionadas para 1 sessão de `/executar-etapa`), escolha orientada de testes preliminares (`Modo A` documental vs. `Modo B` híbrido/TDD com regra segura para repositório vazio), natureza iterativa (`Em Ajuste`) focada exclusivamente em entregar o MVP funcional, documento vivo com `TP-xx.x` + roteiro manual + registro `LAP-xx`/`MEL-xx`, suporte a etapas de remediação pós-auditoria quando necessário e regra formal de que ajustes grandes/melhorias para versões futuras (`MEL-xx`) passam pelo QA primeiramente.
* **Execução Iterativa de Etapa (Fase 3.2 — `executar-etapa`):** atuação como Desenvolvedor Sênior SDD executando 1 etapa por vez (ou retomando etapa em andamento, ou executando correções pontuais oriundas de `Docs/auditorias/` que não exijam ajuste no plano) com bloqueio rígido de pré-requisitos/dependências; Micro-Plano obrigatório validado antes de codificar; testes Modo A ou Modo B TDD (*Red → Green*) + regressão completa + build/lint; até 3 tentativas autônomas para erros técnicos puros e pausa imediata para qualquer impacto em `BRD`/`PRD`/`TRD`, nova dependência ou `TP-xx.x`; zero *scope creep*; progresso centralizado em `Docs/PLANO_IMPLANTACAO.md` (incluindo **Seção 13: `CHANGELOG` e Registro de Erros `ERR-xx`**) + `Docs/STATUS.md`; triagem rigorosa de feedback (`Em Ajuste`, `LAP-xx`, `MEL-xx` → QA primeiro); e **Git sempre transparente sob consulta prévia** (informando branch, merge, arquivos, ausência de segredos, mensagem completa e comandos exatos antes de commitar).
* **Auditoria de QA, Testes, Segurança e UX (Fase 3.3 — `auditoria-qa`):** unifica e substitui a antiga `revisao-seguranca-ux`, atuando como **Auditor Puro** independente em 3 modos (**Pós-MVP**, **Parcial/Intermediária** e **Re-auditoria de Validação**). Nunca altera código de produção nem edita diretamente `BRD`/`PRD`/`TRD`/`PLANO_IMPLANTACAO`; revisa todos os documentos (`DOC-xx`), audita os testes do dev (`TST-xx`), cria e incorpora permanentemente novos testes mantendo bugs reais **ativos como `Red`** (`BUG-xx`), audita segurança aprofundada (`VUL-xx`, distinto dos controles base `SEC-xx` do TRD) e UX em 2 camadas (inspeção da aplicação viva quando possível + análise estática e roteiro guiado, `UX-xx`), emite **Veredito Formal** em 3 estados (`Aprovado para Lançamento`, `Aprovado com Ressalvas`, `Reprovado — Correção Obrigatória`) em `Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md`, informa explicitamente o usuário sobre o relatório e lembra de avaliar melhorias futuras (`MEL-xx`), orienta a ordem exata de retorno ao fluxo (**Caminho B — Híbrido**: direto ao `/executar-etapa` com Modelo 1B em correções pontuais sem ajuste no plano, ou via `/plano-implantacao` e `/spec-*` quando exigirem ajustes) e aplica **Git transparente sob consulta prévia**.
* **Arquitetura de Chats Separados + Torre de Controle (`init-projeto`):** cada etapa especialista roda em um **chat novo e limpo** com sua persona específica; o chat onde `/init-projeto` é executado permanece **separado e fixo como Consultor / Torre de Controle** (Modo 1: setup de `README.md`, `Docs/STATUS.md` e validação das 9 skills; Modo 2: releitura sincronizada de `Docs/STATUS.md` e artefatos em disco, consultoria SDD, checklist de prontidão, comando pronto para o próximo chat especialista e guia de ciclo `v2+` via `MEL-xx`). Ao mudar de etapa aprovada, o novo chat chama diretamente `/<proxima-skill>`; `/retomar` é usado para continuar a **mesma etapa** em outro chat. Pendências no `STATUS.md` são qualificadas por origem (`BRD/PEN-xx`, `PRD/PEN-xx`, `TRD/PEN-xx`, `PLANO/PEN-xx`).
* **Padrão de Skills no `Template/`:** `.agents/skills/<nome>/SKILL.md` (descoberta automática no Antigravity/Codex), com `AGENTS.md` como fonte única de verdade e ponteiros curtos em `GEMINI.md` e `CLAUDE.md`. Usar `description:` em linha única no *frontmatter* YAML (validado para reconhecimento nativo no menu `/`) e templates longos em `resources/`.
* **Idioma e profundidade:** Português (PT-BR) em tudo (mantendo termos técnicos consagrados em inglês), com suporte aos perfis **Enxuto** (MVP/simples) e **Completo** (sistemas maiores).
* **Ordem de construção:** Validar e refinar cada documento em `Documentos/` e materializar incrementalmente sua respectiva skill genérica dentro de `Template/.agents/skills/`.

---

## 2. Status dos Documentos (`Documentos/`)

| Documento | Descrição | Status |
| :--- | :--- | :--- |
| `Documentos/fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md` | Visão geral da metodologia Vibe Code Sensato (SDD — sincronizado com `auditoria-qa`) | Base / Referência |
| `Documentos/especificacao_brd.md` | Especificação de geração do BRD | Aprovado |
| `Documentos/especificacao_prd.md` | Especificação de geração do PRD | Aprovado |
| `Documentos/especificacao_trd.md` | Especificação de geração do TRD | Aprovado |
| `Documentos/especificacao_plano_implantacao.md` | Especificação de geração do Plano de Implantação (Fase 3.1 — sincronizado com Seção 13 e `auditoria-qa`) | Aprovado |
| `Documentos/especificacao_executar_etapa.md` | Especificação da execução iterativa de etapas e testes (Fase 3.2 — sincronizado com `auditoria-qa`) | Aprovado |
| `Documentos/especificacao_auditoria_qa.md` | Especificação da Auditoria de QA, Testes, Segurança e UX (Fase 3.3 — `auditoria-qa`) | Aprovado |
| `Documentos/especificacao_template_e_skills.md` | Arquitetura do `Template/`, inicialização, Torre de Controle (`init-projeto`) e catálogo completo das 9 skills | Aprovado |

---

## 3. Status da Construção do `Template/`

* **Concluído em `Template/` (100% materializado e validado em *dry run*):**
  * `Template/AGENTS.md`, `Template/GEMINI.md`, `Template/CLAUDE.md`, `Template/README.md` — Arquivos raiz multi-harness (fonte única de verdade, ponteiros finos e esqueleto genérico).
  * `Template/Docs/STATUS.md` — Esqueleto estruturado do barramento vivo entre o Chat Consultor (`/init-projeto`) e os chats especialistas.
  * `Template/.agents/skills/init-projeto/SKILL.md` — Skill de inicialização e Torre de Controle Consultiva (Modo 1 Setup + Modo 2 Consultor Contínuo, orientação de chat fixo separado, checklist de prontidão e handoff).
  * `Template/.agents/skills/init-projeto/resources/modelos_consultoria_e_handoff.md` — Modelos sob demanda para Setup, Painel de Acompanhamento/Handoff, Matriz de Prontidão e Guia de Ciclo `v2+`.
  * `Template/.agents/skills/spec-brd/SKILL.md` e `resources/template_brd.md` — Fase 2.1 (Analista de Negócios / Requisitos).
  * `Template/.agents/skills/spec-prd/SKILL.md` e `resources/template_prd.md` — Fase 2.2 (Product Owner).
  * `Template/.agents/skills/spec-trd/SKILL.md` e `resources/template_trd.md` — Fase 2.3 (Arquiteto / Analista de Sistemas).
  * `Template/.agents/skills/plano-implantacao/SKILL.md` e `resources/template_plano_implantacao.md` — Fase 3.1 (Tech Lead Consultivo — Mermaid `F33` atualizado).
  * `Template/.agents/skills/executar-etapa/SKILL.md` e `resources/modelos_interacao_etapa.md` — Fase 3.2 (Desenvolvedor Sênior SDD — inclui Modelo 1B Pós-Auditoria).
  * `Template/.agents/skills/auditoria-qa/SKILL.md`, `resources/template_relatorio_auditoria.md` e `resources/modelos_interacao_auditoria.md` — Fase 3.3 (Auditor Puro QA, Segurança `VUL-xx` e UX).
  * `Template/.agents/skills/encerrar/SKILL.md` e `Template/.agents/skills/retomar/SKILL.md` — Transversais (gestão de contexto e memória em `Docs/sessoes/`).
  * `Template/Docs/sessoes/.gitkeep` e `Template/Docs/auditorias/.gitkeep` — Diretórios base.
* **Pendente em `Template/`:**
  * Nenhum item pendente (teste seco validado com 0 erros: 9/9 skills YAML em linha única, 19/19 links internos OK e 0 vazamentos/colisões).

---

## 4. Skills Locais deste Projeto (`.agents/skills/`)

* `.agents/skills/encerrar/SKILL.md` — Criada e validada como `/encerrar` (salva resumos em `Documentos/sessoes/` e atualiza `Documentos/STATUS.md`).
* `.agents/skills/retomar/SKILL.md` — Criada e validada como `/retomar` (restaura contexto em chats limpos lendo `Documentos/STATUS.md` e a última sessão).

---

## 5. Pendências Abertas

* [x] Revisar detalhadamente `Documentos/especificacao_brd.md` e criar `Template/.agents/skills/spec-brd/`
* [x] Revisar detalhadamente `Documentos/especificacao_prd.md` e criar `Template/.agents/skills/spec-prd/`
* [x] Revisar detalhadamente `Documentos/especificacao_trd.md` e criar `Template/.agents/skills/spec-trd/`
* [x] Criar e aprovar `Documentos/especificacao_plano_implantacao.md` e criar `Template/.agents/skills/plano-implantacao/`
* [x] Criar e aprovar `Documentos/especificacao_executar_etapa.md`, sincronizar Seção 13 (`CHANGELOG` e `ERR-xx`) e criar `Template/.agents/skills/executar-etapa/`
* [x] Definir/especificar e aprovar a Fase 3.3 (`Documentos/especificacao_auditoria_qa.md`), criar `Template/.agents/skills/auditoria-qa/` + `Template/Docs/auditorias/.gitkeep` e sincronizar o fluxo de QA/`MEL-xx`
* [x] Revisar detalhadamente `Documentos/especificacao_template_e_skills.md` (padrão de `description:` em linha única no `SKILL.md`, referências às specs da Fase 3, seções `8.4`/`13` do BRD, arquitetura de chats separados + Torre de Controle `init-projeto` e melhorias de integração entre etapas)
* [x] Completar os itens finais de `Template/` (`AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, `README.md`, `Docs/STATUS.md` esqueleto e skill `init-projeto` + `resources/`) e realizar validação final (*dry run* — 0 erros)

---

## 6. Próximo Passo Imediato

Revisar o `Template/` finalizado, salvar o fechamento desta sessão com `/encerrar` (se desejado) e testar o template copiando o conteúdo de `Template/` para um projeto real de teste iniciando pelo chat fixo `/init-projeto`.
