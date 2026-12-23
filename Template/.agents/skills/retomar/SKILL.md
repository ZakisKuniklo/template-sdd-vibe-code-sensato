---
name: retomar
description: Restaura o contexto do projeto em um chat novo lendo Docs/STATUS.md, a última sessão salva em Docs/sessoes/ e apenas os documentos SDD necessários para a fase atual.
---

# Skill: Retomar Sessão (`retomar`)

Restaure rapidamente o contexto completo do projeto em uma conversa limpa, carregando apenas os documentos necessários para a fase atual sem desperdiçar tokens. Ideal para **continuar a mesma etapa em um novo chat** após `/encerrar` *(para iniciar uma nova etapa já desbloqueada, o usuário também pode abrir um chat novo e acionar diretamente `/<proxima-skill>`, ou consultar o chat fixo `/init-projeto`)*.

## 1. Fronteiras Obrigatórias (O que NÃO fazer)

* **Leitura seletiva (economia de contexto):** nunca carregar todos os documentos de `Docs/` nem percorrer todo o código-fonte de uma vez durante a retomada.
* **Não alterar código nem documentos antes do alinhamento:** apresente primeiro o briefing e aguarde a confirmação do usuário (exceto se o usuário já enviou uma tarefa explícita junto com `/retomar`; nesse caso, apresente um briefing breve de 3 a 5 linhas confirmando o contexto e inicie diretamente o foco solicitado).
* **Respeitar a fase SDD:** nunca sugerir nem iniciar codificação se os documentos obrigatórios da Fase 2 (`Docs/BRD.md`, `Docs/PRD.md` quando não dispensado, e `Docs/TRD.md`) ainda não estiverem com status `Aprovado`.
* **Idioma:** Português (PT-BR), mantendo siglas/termos técnicos consagrados em inglês.

## 2. Ordem de Leitura Otimizada

1. **Ler o painel de status (`Docs/STATUS.md`):**
   * Recuperar nome do projeto, perfil (`Enxuto` ou `Completo`), fase/etapa atual, status dos artefatos e próximo passo registrado.
   * Se `Docs/STATUS.md` não existir, ler `README.md` (se houver) e listar `Docs/` para reconstruir o estado inicial, avisando o usuário (e sugerindo `/init-projeto` para projeto novo ou `/convert-projeto` se o workspace já tiver código/documentação pré-existente).

2. **Ler apenas o último resumo de sessão (`Docs/sessoes/`):**
   * Listar os arquivos em `Docs/sessoes/` (ignorando `.gitkeep`) em ordem decrescente de nome e ler **apenas o mais recente**.
   * Consultar uma sessão anterior somente se o último resumo referenciar explicitamente uma dependência crítica não repetida nele.

3. **Carregar apenas os documentos-base necessários para a fase atual:**
   * **Fase 1 (Setup / Conversão):** ler apenas `README.md` e `Docs/CONTEXTO_CONVERSAO.md` (se existirem).
   * **Fase 2 (Análise — BRD / PRD / TRD):**
     * Se existir `Docs/CONTEXTO_CONVERSAO.md`, consultar as seções correspondentes à fase atual (cabeçalho + Seções `1, 2, 7, 8` e a seção temática: `3` para BRD, `4 e 6` para PRD, `5 e 6` para TRD — respeitando a salvaguarda de `Confiabilidade` da Seção 2).
     * Em revisão do BRD: ler `Docs/BRD.md` (se já houver rascunho).
     * Preparando ou revisando o PRD: ler `Docs/BRD.md` (e rascunho de `Docs/PRD.md`, se existir).
     * Preparando ou revisando o TRD: ler `Docs/BRD.md` e `Docs/PRD.md` (se não estiver marcado como `Dispensado`), além do rascunho de `Docs/TRD.md` (se existir).
   * **Fase 3 (Plano, Codificação, Testes e Auditoria QA):**
     * Ler `Docs/TRD.md` (incluindo o caminho da pasta isolada `./<nome-do-repositorio>/`) e `Docs/PLANO_IMPLANTACAO.md` (se existir) — além das Seções `1, 2, 6, 7 e 8` de `Docs/CONTEXTO_CONVERSAO.md` quando convertido.
     * Consultar `Docs/BRD.md` e `Docs/PRD.md` **apenas sob demanda** quando precisar validar um `RN-xx`, `RF-xx` ou `CA-xx` específico da etapa em foco.
     * Na Fase 3.3 (Auditoria Pós-MVP, Parcial, `Auditoria de Baseline` ou Re-auditoria), listar também `Docs/auditorias/` se já houver relatório anterior.
   * **Se o usuário já indicou um foco específico no comando** (ex.: `/retomar vamos ajustar o TRD`), priorizar a leitura do documento ou etapa indicada.

## 3. Briefing de Retomada

Apresente ao usuário um resumo objetivo (máximo de **10 a 12 linhas**) contendo:

* **Projeto e Fase Atual:** nome, perfil (`Enxuto`/`Completo`) e fase/etapa em andamento.
* **Status dos Documentos SDD:** `BRD`, `PRD` (ou `Dispensado`), `TRD` e `PLANO_IMPLANTACAO`.
* **Resumo da Última Sessão:** o que foi concluído e as decisões mais recentes.
* **Pendências / Bloqueios Abertos:** itens pendentes qualificados por origem (ex.: `BRD/PEN-01`, `TRD/PEN-01`, `CONV-01`, `QA/BUG-01`, `QA/VUL-01`, `QA/UX-01`, `QA/DOC-01`, testes `Red` ou validações).
* **Próximo Passo Sugerido:** ação recomendada e qual skill acionar (ex.: `/spec-brd`, `/spec-prd`, `/spec-trd`, `/plano-implantacao`, `/executar-etapa` ou `/auditoria-qa`), lembrando que o chat fixo `/init-projeto` permanece disponível para acompanhamento geral.

## 4. Continuidade

* Aguarde a confirmação ou o direcionamento do usuário antes de executar alterações (a menos que ele já tenha instruído o foco no próprio `/retomar`).
* Ao finalizar um bloco relevante de trabalho ou notar que a conversa ficou extensa, lembre o usuário de acionar `/encerrar`.
