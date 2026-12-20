---
name: encerrar
description: Compacta e salva o estado atual deste projeto (criação do template SDD) em Documentos/sessoes e atualiza Documentos/STATUS.md ao final de uma sessão ou antes de trocar de chat.
---

# Skill: Encerrar Sessão (Projeto Template SDD)

Esta skill persiste as decisões, alterações e pendências da conversa atual para que o usuário possa abrir um novo chat limpo e continuar sem perda de contexto usando a skill `retomar`.

## Regras Obrigatórias

* **Nunca salvar arquivos específicos deste projeto dentro de `Template/`.** Toda gestão de memória deste projeto fica exclusivamente em `Documentos/STATUS.md` e `Documentos/sessoes/`.
* **Não iniciar novas tarefas nem editar outros documentos** durante o encerramento — apenas consolidar e persistir o que já foi feito nesta sessão.
* **Idioma:** Português (PT-BR).

## Procedimento Passo a Passo

1. **Levantar o que aconteceu na sessão atual:**
   * Identificar o foco principal da conversa (ex.: revisão detalhada de um documento específico em `Documentos/`, decisões de arquitetura ou construção de arquivos em `Template/`).
   * Listar todos os arquivos criados, alterados ou revisados na sessão.
   * Listar todas as decisões tomadas (com justificativa curta), mudanças de escopo e eventuais pendências ou dúvidas ainda abertas.
   * Verificar se houve alteração no status de revisão/aprovação de algum documento (`Em Revisão`, `Revisado`, `Aprovado`) ou na construção de `Template/`.

2. **Ler o estado anterior (se existir):**
   * Ler `Documentos/STATUS.md` para preservar o histórico acumulado de decisões e o status dos demais documentos que não foram tocados nesta sessão.

3. **Obter data e hora atuais:**
   * Usar a data/hora local atual para nomear o arquivo de sessão no padrão `YYYY-MM-DD_HHMM_sessao.md` (ex.: `2026-12-16_1200_sessao.md`). Se já existir um arquivo com o mesmo minuto, adicionar sufixo `_2`, `_3`, etc.

4. **Gravar o resumo da sessão em `Documentos/sessoes/YYYY-MM-DD_HHMM_sessao.md`:**
   Usar exatamente esta estrutura:

   ```markdown
   # Resumo de Sessão — YYYY-MM-DD HH:MM

   * **Foco da Sessão:** [Ex.: Revisão detalhada de especificacao_brd.md]
   * **Fase Atual do Projeto:** [Ex.: Refinamento da Metodologia (Documentos/) | Construção do Template/]

   ## 1. O que foi concluído
   * [Item objetivo + caminho do arquivo alterado/criado]

   ## 2. Decisões Tomadas
   * **[Tema]:** [Decisão e justificativa breve]

   ## 3. Alterações no Status dos Artefatos
   * `Documentos/<arquivo>.md`: [Status anterior] -> [Novo status]

   ## 4. Pendências e Pontos em Aberto
   * [ ] [Pendência ou decisão futura — ou "Nenhuma pendência aberta."]

   ## 5. Próximo Passo Recomendado
   * [Ação exata sugerida para o próximo chat, ex.: "Abrir novo chat com `/retomar` e revisar detalhadamente `Documentos/especificacao_prd.md`."]
   ```

5. **Atualizar `Documentos/STATUS.md`:**
   * Atualizar a data da última atualização e o link para o novo arquivo em `Documentos/sessoes/`.
   * Atualizar a tabela de status dos documentos em `Documentos/` e dos itens planejados para `Template/`.
   * Incorporar novas decisões-chave relevantes (mantendo a lista concisa e sem duplicatas).
   * Atualizar a seção **Próximo Passo Imediato** e **Pendências Abertas**.

6. **Validar e responder ao usuário:**
   * Confirmar que `Documentos/sessoes/<arquivo>.md` e `Documentos/STATUS.md` foram gravados com sucesso e que nada específico deste projeto foi escrito em `Template/`.
   * Apresentar um resumo curto (5 a 8 linhas) do que ficou salvo e informar que o usuário já pode abrir um novo chat limpo e acionar `/retomar`.
