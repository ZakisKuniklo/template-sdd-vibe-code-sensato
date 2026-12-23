---
name: encerrar
description: Compacta decisões, alterações, pendências e estado atual do projeto em Docs/sessoes/ e atualiza Docs/STATUS.md antes de trocar ou encerrar o chat.
---

# Skill: Encerrar Sessão (`encerrar`)

Consolide e persista o estado atual do projeto antes de limpar o contexto ou trocar de chat, garantindo continuidade sem perda de decisões quando o usuário executar `/retomar` em uma nova conversa.

## 1. Fronteiras Obrigatórias (O que NÃO fazer)

* **Não editar código-fonte nem iniciar novas tarefas** durante o encerramento — apenas consolidar e registrar o que já foi feito nesta sessão.
* **Nunca gravar segredos:** não incluir senhas, chaves de API, tokens, credenciais ou valores de `.env` em `Docs/sessoes/` nem em `Docs/STATUS.md`.
* **Não inventar aprovações ou resultados:** registrar apenas decisões, alterações e testes realmente ocorridos na sessão.
* **Idioma:** Português (PT-BR), mantendo siglas/termos técnicos consagrados em inglês (BRD, PRD, TRD, MVP, API, Stack).

## 2. Procedimento Passo a Passo

1. **Levantar o que aconteceu na sessão atual:**
   * Identificar o foco principal e a fase/etapa SDD atual (`Fase 1: Setup`, `Fase 2: Análise [BRD/PRD/TRD]`, `Fase 3.1: Plano`, `Fase 3.2: Execução Iterativa`, `Fase 3.3: Auditoria de QA, Segurança e UX`).
   * Listar os arquivos criados, alterados ou revisados na sessão.
   * Listar decisões tomadas (com justificativa breve), alterações de escopo e pendências/bloqueios em aberto (como `PEN-xx` bloqueantes ou bugs pendentes).
   * Se houve codificação na Fase 3, registrar quais etapas do `Docs/PLANO_IMPLANTACAO.md` avançaram e quais testes/validações foram executados (com resultado).

2. **Ler `Docs/STATUS.md` (se existir):**
   * Preservar metadados do projeto (nome, objetivo, perfil `Enxuto`/`Completo`), decisões acumuladas relevantes e status dos artefatos que não foram alterados nesta sessão.

3. **Definir o nome do arquivo de sessão:**
   * Usar a data e hora local atual no formato `Docs/sessoes/YYYY-MM-DD_HHMM_sessao.md` (criando `Docs/sessoes/` caso ainda não exista).
   * Se já existir um arquivo no mesmo minuto, adicionar sufixo `_2`, `_3`, etc.

4. **Gravar o resumo em `Docs/sessoes/YYYY-MM-DD_HHMM_sessao.md`:**
   Utilizar esta estrutura padrão:

   ```markdown
   # Resumo de Sessão — YYYY-MM-DD HH:MM

   * **Foco da Sessão:** [Resumo objetivo do tema trabalhado]
   * **Fase / Etapa Atual:** [Ex.: Fase 2.1 (BRD) | Fase 3.2 — Etapa 2 do Plano]

   ## 1. O que foi concluído
   * [Entrega objetiva + caminho dos arquivos criados/alterados]

   ## 2. Decisões Tomadas
   * **[Tema]:** [Decisão e justificativa curta]

   ## 3. Alterações no Status dos Artefatos
   * `Docs/<arquivo>.md`: [Status anterior] -> [Novo status] *(ou "Sem alteração de status documental.")*

   ## 4. Testes e Validações *(incluir na Fase 3 ou quando aplicável)*
   * [Comando/teste executado e resultado — ou omitir se ainda na Fase 1/2]

   ## 5. Pendências e Bloqueios
   * [ ] [Pendência, dúvida ou bloqueio aberto — ou "Nenhuma pendência aberta."]

   ## 6. Próximo Passo Recomendado
   * [Ação exata para o próximo chat: ao **continuar a mesma etapa**, abrir chat novo com `/retomar`; ao **iniciar uma nova etapa**, abrir chat novo e chamar diretamente `/<proxima-skill>` — ou consultar o chat fixo `/init-projeto`.]
   ```

5. **Atualizar (ou criar) `Docs/STATUS.md`:**
   * Atualizar data/hora da última atualização, fase/etapa atual, mapa de progresso das fases e o link para o arquivo recém-gravado em `Docs/sessoes/`.
   * Manter a tabela de status dos artefatos SDD atualizada (`Docs/CONTEXTO_CONVERSAO.md` quando convertido, `Docs/BRD.md`, `Docs/PRD.md` [incluindo `Dispensado` quando aplicável], `Docs/TRD.md`, `Docs/PLANO_IMPLANTACAO.md`, `Docs/auditorias/`) e preservar o campo `Repositório / Pasta do Código` (`./<nome-do-repositorio>/`).
   * Consolidar decisões-chave relevantes (sem duplicar entradas antigas) e qualificar pendências com o documento/origem (`BRD/PEN-xx`, `PRD/PEN-xx`, `TRD/PEN-xx`, `PLANO/PEN-xx`, `CONV-xx`, `QA/BUG-xx`, `QA/VUL-xx`, `QA/UX-xx`, `QA/DOC-xx`).
   * Atualizar **Pendências e Bloqueios Abertos**, **Próxima Ação Recomendada** e **Próximo Comando Pronto**.
   * Caso `Docs/STATUS.md` ainda não exista, criá-lo seguindo a estrutura oficial (Metadados, Mapa de Fases, Status dos Artefatos, Execução/Qualidade, Decisões-Chave, Pendências e Última Sessão/Próximo Comando).

6. **Validar e responder ao usuário:**
   * Confirmar que `Docs/sessoes/<arquivo>.md` e `Docs/STATUS.md` foram gravados com sucesso e sem dados sensíveis.
   * Entregar um resumo curto (5 a 8 linhas) do que ficou salvo e orientar claramente o próximo passo: abrir um **chat novo e limpo** (com `/retomar` para continuar a mesma etapa, ou diretamente com `/<proxima-skill>` para iniciar a etapa seguinte — lembrando que o chat fixo `/init-projeto` pode ser consultado para acompanhar o progresso geral).
