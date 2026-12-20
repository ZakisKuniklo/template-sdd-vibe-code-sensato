---
name: retomar
description: Restaura o contexto deste projeto (criação do template SDD) em um chat novo lendo Documentos/STATUS.md e a última sessão salva sem desperdiçar tokens.
---

# Skill: Retomar Sessão (Projeto Template SDD)

Esta skill restaura rapidamente o estado do projeto em uma conversa limpa, carregando apenas o contexto necessário para continuar o trabalho focado em um documento ou etapa específica.

## Regras Obrigatórias

* **Economia de contexto:** NÃO ler todos os documentos de `Documentos/` de uma vez durante a retomada. Ler primeiro `Documentos/STATUS.md` e a sessão mais recente; carregar apenas o documento-alvo se o usuário já tiver especificado qual quer trabalhar neste chat.
* **Respeitar a separação de pastas:** `Documentos/` guarda a metodologia e o estado deste projeto; `Template/` guarda exclusivamente arquivos genéricos e reutilizáveis para projetos futuros.
* **Não fazer alterações nem editar arquivos** antes de apresentar o briefing e receber a confirmação/direcionamento do usuário (exceto se o usuário já pediu uma ação concreta junto com `/retomar`, caso em que você deve confirmar o entendimento ou começar diretamente o foco pedido após carregar o documento-alvo).
* **Idioma:** Português (PT-BR).

## Procedimento Passo a Passo

1. **Ler o painel de status:**
   * Ler `Documentos/STATUS.md`. Se o arquivo não existir, listar `Documentos/` e `Template/` para reconstruir o panorama inicial e avisar o usuário.

2. **Ler o último resumo de sessão (se houver):**
   * Listar os arquivos em `Documentos/sessoes/` (ignorando `.gitkeep`) ordenados por nome decrescente e ler **apenas o mais recente** (e, se esse último resumo mencionar explicitamente uma dependência de sessão anterior, ler apenas o trecho necessário).

3. **Verificar se o usuário já indicou um foco no próprio prompt:**
   * Exemplo: `"/retomar e vamos detalhar o especificacao_brd.md"`.
   * Se o usuário indicou um documento específico, ler **esse documento específico** (e `Documentos/fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md` apenas se necessário para referência cruzada).
   * Se o usuário não indicou um foco específico, **não** ler os demais arquivos de especificação ainda — manter a janela de contexto leve.

4. **Apresentar um Briefing de Retomada conciso (máx. 12 linhas):**
   Incluir:
   * **Fase atual do projeto** e principais decisões arquiteturais já fechadas.
   * **Resumo do status dos documentos** em `Documentos/` (quais estão `Aprovado`, `Em Revisão` ou `Pendente`).
   * **O que foi concluído na última sessão** e eventuais **pendências abertas**.
   * **Próximo passo sugerido** (ou confirmação de que o documento-alvo pedido pelo usuário já foi carregado e está pronto para discussão detalhada).

5. **Aguardar direcionamento (ou iniciar o foco solicitado):**
   * Se o usuário ainda não escolheu o tema deste chat, perguntar qual documento ou etapa ele deseja abordar agora (ex.: revisar `especificacao_brd.md`, `especificacao_prd.md`, `especificacao_trd.md`, `especificacao_template_e_skills.md` ou iniciar a construção de `Template/`).
   * Lembrar ao final, se pertinente, que ao terminar o trabalho neste documento o usuário pode acionar `/encerrar` para salvar as definições antes de abrir o próximo chat.
