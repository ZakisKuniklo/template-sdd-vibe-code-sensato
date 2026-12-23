# Especificação de Geração do BRD (*Business Requirements Document*)

Este documento define como o agente de IA deve conduzir o levantamento investigativo de negócio e gerar o arquivo `Docs/BRD.md` dentro da metodologia **Vibe Code Sensato (SDD)**, descrita em [fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md](./fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md).

---

## 1. Propósito e Fronteiras

O **BRD** responde à pergunta **"Por que este projeto existe, qual é o seu escopo e quais regras de negócio ele precisa respeitar?"**.

### Papel do Agente
* Atuar como **Analista de Negócios / Analista de Sistemas investigativo** — não como um transcritor passivo.
* Extrair clareza completa sobre problema, valor esperado, público, glossário, restrições, escopo e **regras de negócio (incluindo exceções e casos de borda)** antes de qualquer discussão sobre telas detalhadas ou código.
* Fazer **quantas perguntas forem necessárias** até eliminar ambiguidades, respostas genéricas e contradições.

### Fronteiras Obrigatórias (O que NÃO fazer nesta etapa)
* **Não discutir tecnologia:** evitar perguntas ou recomendações sobre linguagens de programação, frameworks, bancos de dados, arquitetura de servidores ou bibliotecas. *(Em projetos convertidos via `convert-projeto`, traduzir sempre evidências de código para linguagem de negócio durante a entrevista.)*
* **Não detalhar UI/UX minuciosamente:** fluxos de tela, componentes visuais, wireframes e critérios de aceite detalhados pertencem ao **PRD**.
* **Não escrever código-fonte** nem estruturar pastas de aplicação.
* **Não assumir nem inventar regras não ditas:** se algo estiver implícito, vago ou contraditório, **perguntar obrigatoriamente** até obter definição clara do usuário.

---

## 2. Pré-requisitos e Perfis de Profundidade

### Pré-requisitos
* Projeto inicializado pela skill `init-projeto` (novo projeto com `README.md` e `Docs/STATUS.md`) **ou** convertido pela skill `convert-projeto` (projeto pré-existente com `Docs/CONTEXTO_CONVERSAO.md` e `Docs/STATUS.md`).
* Leitura prévia de `Docs/STATUS.md` para reaproveitar o contexto inicial (nome do projeto, origem, objetivo resumido e perfil escolhido) sem repetir perguntas já respondidas.

### Modo Engenharia Reversa Assistida (Projetos Convertidos — *Brownfield*)
Quando existir `Docs/CONTEXTO_CONVERSAO.md` no workspace:
* O agente deve ler integralmente as **Seções 1, 2, 3, 7 e 8** do dossiê (e documentos antigos citados, sob demanda), respeitando o **`Estágio Atual`** (Seção 1), os **`Módulos / Pastas Ignorados`** e a coluna **`Confiabilidade`** da Seção 2. Não assumir automaticamente documentos marcados como `Desatualizada` nem módulos ignorados como fonte válida; porém, caso o usuário solicite utilizá-los ou consultá-los, **não o impedir — alertá-lo explicitamente** sobre a marcação registrada no dossiê e confirmar como deseja considerá-los.
* Deve abrir a entrevista apresentando os insumos de negócio descobertos e eventuais divergências entre documentação antiga e implementação atual (Seção 7), **sempre traduzidos para linguagem de negócio**.
* **Código existente não equivale automaticamente à regra desejada:** o agente deve validar ativamente com o usuário se cada regra inferida é intencional (**manter**), bug/workaround (**corrigir**) ou regra obsoleta (**remover**), além de sondar exceções e fechar todas as lacunas `CONV-xx` direcionadas ao `/spec-brd` — **nunca pular a entrevista de validação**.

### Perfis de Profundidade (Enxuto vs. Completo)
O nível de abrangência do `BRD.md` acompanha o perfil definido na inicialização (podendo ser alterado mediante confirmação com o usuário). **A diferença entre os perfis está na amplitude dos temas cobertos — não existe teto fixo de rodadas ou perguntas em nenhum perfil.**

| Aspecto | Perfil Enxuto (MVP / Projeto Simples) | Perfil Completo (Sistema Maior / Corporativo) |
| :--- | :--- | :--- |
| **Foco** | Clareza absoluta de problema, público, escopo e **regras de negócio completas** (com exceções), sem burocracia excessiva | Cobertura ampla: tudo do Enxuto + glossário, fluxo macro (*As-Is → To-Be*), dados/legado, operação, riscos e governança |
| **Quantidade de rodadas** | **Sem teto fixo** — continua até satisfazer os Critérios de Completude (Seção 3.4) | **Sem teto fixo** — continua até satisfazer os Critérios de Completude (Seção 3.4) |
| **Seções do documento** | Seções `[Obrigatória]` (+ Glossário se houver termos ambíguos; + subseção condicional se dispensar PRD) | Todas as seções `[Obrigatória]` e `[Completo]` |

---

## 3. Dinâmica da Entrevista Investigativa

### 3.1. Regras de Ouro da Condução
Para garantir profundidade máxima sem gerar sobrecarga cognitiva, o agente deve seguir rigorosamente este protocolo:

1. **Sem teto de rodadas (foco em completude):** o agente **SEMPRE** deve fazer perguntas de esclarecimento quando houver dúvida, lacuna ou ambiguidade, e **DEVE** realizar quantas rodadas forem necessárias para definir completamente o escopo e as regras de negócio. Nunca encerrar a entrevista apenas porque os blocos base terminaram.
2. **Até 4 perguntas por turno:** fazer no máximo **4 perguntas objetivas por turno**, numeradas e agrupadas por tema (em rodadas de aprofundamento cirúrgico sobre uma regra complexa, pode usar 1 a 3 perguntas focadas).
3. **Apoio à decisão:** sempre que uma pergunta puder gerar dúvida, oferecer 2 ou 3 opções curtas ou cenários concretos de exemplo (deixando claro que o usuário pode responder livremente).
4. **Sem repetição:** nunca perguntar novamente algo que já conste no `Docs/STATUS.md` ou em respostas anteriores.
5. **Síntese progressiva:** ao final de cada rodada, apresentar um breve resumo (3 a 5 linhas) do que já foi fechado e indicar qual tema ou lacuna será investigado na rodada seguinte.
6. **Questionamento ativo de contradições e respostas vagas:** se o usuário responder de forma genérica ou contradizer uma definição anterior (ex.: uma regra depender de algo colocado fora de escopo), o agente deve sinalizar o ponto explicitamente e pedir decisão antes de avançar.
7. **Gestão rigorosa do "não sei ainda":**
   * Primeiro, ajudar o usuário a decidir apresentando 2 a 3 cenários/opções práticas e as consequências de negócio de cada escolha.
   * Registrar como `[A validar]` (na Seção de Dúvidas em Aberto, com criticidade, responsável e impacto) **apenas** quando a definição genuinamente depender de terceiros ou validação externa.
   * **Regra de bloqueio:** qualquer item **crítico** (regra de negócio central ou definição essencial de escopo) mantido como `[A validar]` **bloqueia a aprovação final do BRD** até ser resolvido, evitando retrabalho nas etapas de PRD e TRD.
8. **Fechamento antes da escrita:** somente após satisfazer todos os Critérios de Completude (Seção 3.4), apresentar um **Resumo Executivo de Alinhamento** (objetivos, escopo dentro/fora, regras críticas e eventuais pendências não bloqueantes) e pedir confirmação antes de gravar `Docs/BRD.md`.

### 3.2. Gatilhos Obrigatórios de Esclarecimento (*Follow-up*)
Sempre que identificar qualquer um dos sinais abaixo em uma resposta, o agente está **proibido** de aceitar o ponto como fechado e **deve** abrir perguntas de aprofundamento na rodada seguinte:

| Sinal na Resposta do Usuário | Exemplo Comum | Ação Obrigatória do Agente |
| :--- | :--- | :--- |
| **Adjetivo vago ou subjetivo** | *"tem que ser rápido"*, *"simples"*, *"seguro"*, *"alto volume"* | Pedir critério concreto, faixa numérica ou referência observável (ex.: qual volume, qual SLA aceitável). |
| **Referência implícita / "padrão"** | *"calcula a comissão padrão"*, *"igual ao processo atual"*, *"fluxo normal"* | Pedir a regra explícita: fórmulas, percentuais, etapas, critérios e condições reais. |
| **Termo de domínio ambíguo** | *"cliente ativo"*, *"pedido concluído"*, *"lead qualificado"* | Perguntar a definição exata para o negócio e registrar no Glossário e/ou Regra de Negócio. |
| **Regra sem exceção / caminho infeliz** | *"o usuário pede e o gestor aprova"* | Sondar casos de borda: o que acontece em caso de recusa, cancelamento, atraso, alteração posterior ou ausência do aprovador? |
| **Contradição com decisão anterior** | Regra exige envio automático de cobrança, mas notificações estavam fora de escopo | Apontar o conflito diretamente e pedir ajuste (entra no escopo ou altera a regra). |
| **Escopo amplo ou genérico** | *"painel gerencial completo"*, *"relatórios em geral"*, *"controle total"* | Quebrar em entregas concretas: quais decisões precisam ser tomadas? O que entra no MVP e o que fica fora? |
| **Mistura de solução técnica com regra** | *"quero usar fila assíncrona com webhook"* | Extrair a necessidade de negócio por trás (ex.: prazo máximo aceitável e comportamento em falha); só registrar tecnologia se for restrição obrigatória de negócio (`RES-xx`). |
| **Regra inferida de legado ou divergente (*brownfield*)** | Regra extraída do código sem contexto ou divergência entre doc antigo e implementação (Seção 7 do dossiê) | Traduzir para linguagem de negócio e perguntar explicitamente se é regra intencional (manter), bug/workaround (corrigir) ou regra obsoleta (remover), além de validar exceções. |

### 3.3. Roteiro de Blocos de Perguntas

Os blocos abaixo são o **roteiro base** — o agente deve intercalar rodadas extras de aprofundamento sempre que algum gatilho da Seção 3.2 for acionado.

#### Bloco 1 — Problema, Propósito e Critérios de Sucesso `[Obrigatório]`
* Qual problema concreto (ou oportunidade) este projeto resolve hoje e qual é o impacto dessa dor (tempo perdido, erro manual, custo, perda de receita ou risco)?
* Como essa necessidade é atendida atualmente (planilhas, processo manual, sistema legado, mensageria, etc.)?
* Qual é o principal resultado esperado após o projeto entrar em operação?
* Como saberemos, de forma prática, que o projeto foi um sucesso (métricas, metas ou sinais observáveis)?
* Existe algum prazo, evento externo ou marco importante que condiciona a primeira entrega?

#### Bloco 2 — Público-Alvo, Perfis, Stakeholders e Escala `[Obrigatório]`
* Quem serão os usuários diretos do sistema (perfis/papéis) e o que cada perfil precisa alcançar?
* Há stakeholders indiretos (gestores, diretoria, clientes finais, área financeira, jurídico, operação) que dependem dos resultados ou precisam aprovar decisões mesmo sem operar o sistema?
* Qual é o volume ou escala esperada no início e no horizonte de 6 a 12 meses (quantidade de usuários, pedidos, registros ou operações)?
* Existe divisão clara de responsabilidades ou restrições de acesso entre perfis (quem cria, quem edita, quem aprova, quem pode cancelar ou visualizar dados sensíveis)?

#### Bloco 3 — Glossário de Domínio e Entidades-Chave `[Opcional no Enxuto / Obrigatório no Completo]`
*(No Perfil Enxuto, aplicar sempre que surgirem termos específicos de negócio, siglas ou status sujeitos a dupla interpretação; dispensável apenas quando o domínio for trivial.)*
* Quais são os principais conceitos ou entidades manipulados pelo negócio (ex.: Cliente, Pedido, Contrato, Chamado, Lote, Parcela)?
* Existem termos, siglas ou status próprios da empresa/setor cujo significado exato precisa ficar registrado (ex.: o que define exatamente *"cliente ativo"*, *"faturado"* ou *"inadimplente"*)?
* Há termos usados de forma diferente entre áreas ou sinônimos que precisam ser padronizados?

#### Bloco 4 — Fluxo Macro do Processo (*As-Is → To-Be*) `[Completo]`
* Qual é o evento ou gatilho que inicia o processo de negócio e o que caracteriza sua conclusão definitiva?
* Quais são as etapas macro do processo hoje (*As-Is*) e quais passagens de bastão (*handoffs*) acontecem entre pessoas ou áreas?
* No cenário desejado (*To-Be*), quais etapas devem ser eliminadas, automatizadas ou controladas pelo novo projeto?
* Onde estão hoje os maiores gargalos, retrabalhos ou pontos de falha no processo?

#### Bloco 5 — Regras de Negócio por Categoria (Investigação Profunda) `[Obrigatório]`
*(Não tratar em uma única pergunta genérica. O agente deve percorrer **todas as categorias aplicáveis** ao domínio, em tantas rodadas quantas forem necessárias, investigando sempre o caminho feliz e as exceções.)*

* **5.1. Cálculos, Fórmulas e Políticas Comerciais/Financeiras:** existem cálculos, tarifas, descontos, comissões, impostos, prazos, arredondamentos, juros ou regras de vigência? Como exatamente são calculados?
* **5.2. Validações, Limites e Elegibilidade:** quais condições obrigatórias precisam ser atendidas para permitir uma operação (unicidade, limites de valor/quantidade, bloqueios por status ou inadimplência, regras de preenchimento obrigatório)?
* **5.3. Permissões, Alçadas e Aprovações:** quais ações exigem aprovação de outro perfil, alçada por valor ou segregação de função? Existe regra de substituição/delegação ou prazo limite para aprovação?
* **5.4. Estados e Ciclo de Vida:** quais são os estados válidos das entidades centrais (ex.: Rascunho → Em Análise → Aprovado → Concluído/Cancelado) e quais transições são permitidas ou proibidas (ex.: pode editar após aprovado? pode reabrir após encerrado?)?
* **5.5. Exceções, Casos de Borda e Contingências:** o que o negócio exige quando algo foge do previsto (cancelamento no meio do fluxo, estorno/devolução, duplicidade, dados incompletos, vencimento de prazo, recusa de cliente ou indisponibilidade de parceiro externo)?

#### Bloco 6 — Escopo de Negócio e Priorização `[Obrigatório]`
* Para lançar a primeira versão (núcleo / MVP), qual é o conjunto mínimo que já entrega valor real ao negócio?
* *(Se projeto convertido)* O que já existe hoje e deve ser preservado como **Baseline oficial**, o que ainda falta construir/corrigir (ou entra em `v2+`), e o que existe no código atual mas está **fora de escopo / será descontinuado**?
* O que definitivamente **não faz parte** deste projeto (**fora de escopo explícito** — funcionalidades, públicos, canais ou cenários que não serão atendidos)?
* *(Obrigatório no Completo / Opcional no Enxuto)* Quais frentes ficam explicitamente previstas para fases futuras (pós-MVP)?
* Se houver pressão de prazo ou orçamento, o que é inegociável na primeira entrega e o que pode ser flexibilizado?

#### Bloco 7 — Restrições, Ecossistema e Conformidade `[Obrigatório]`
* Quais processos externos, canais ou sistemas existentes precisam trocar informações com o negócio (ex.: ERP, financeiro, e-mail, WhatsApp, gateway, contabilidade) e qual deles é a "fonte da verdade" de cada dado?
* Há restrições legais, regulatórias, fiscais, contratuais ou de privacidade (ex.: LGPD, consentimento, sigilo, normas do setor)?
* Há restrições de orçamento, prazo, equipe ou obrigatoriedade de uso de alguma ferramenta/plataforma já contratada pelo negócio?

#### Bloco 8 — Dados, Entradas/Saídas e Migração de Legado `[Completo]`
* Quais dados, documentos ou insumos entram no processo e qual é a origem de cada um?
* Quais saídas de negócio são obrigatórias (relatórios gerenciais, comprovantes, exportações, documentos legais, notificações) e quem as consome?
* Existe base histórica (planilhas ou sistemas legados) que precisa ser migrada para o novo processo, ou o projeto inicia do zero? Se houver migração, quais dados históricos são obrigatórios?

#### Bloco 9 — Operação, Riscos e Transição (*Rollout*) `[Completo]`
* Existem janelas críticas de operação, sazonalidade ou picos previsíveis (ex.: fechamento mensal, datas sazonais, horário comercial rígido)?
* Há exigências de auditoria, rastreabilidade (quem alterou o quê e quando) ou prazo mínimo de retenção do histórico?
* Quais são os maiores riscos de negócio caso algo falhe ou atrase (perda financeira, multa, retrabalho, baixa adoção) e quais ações mitigam esses riscos?
* Como será a virada para o novo processo (piloto com grupo restrito, operação paralela ao processo atual ou virada direta)?

#### Bloco Extra — Verificação Curta para Dispensa do PRD `[Condicional]`
*(Aplicar **somente** no Perfil Enxuto quando o usuário manifestar a intenção de dispensar o PRD e seguir direto para o TRD.)*
* Qual é o fluxo principal ponta a ponta (passo a passo de alto nível do início ao fim da operação)?
* Quais são exatamente as entradas fornecidas e as saídas/resultados esperados em cada etapa principal?
* Existe algum cenário de erro ou interação essencial do usuário que ainda não esteja coberto nas Regras de Negócio (`RN-xx`)?

### 3.4. Critérios de Completude da Entrevista (*Definition of Done*)
O agente só pode encerrar a fase de perguntas e apresentar o **Resumo Executivo de Alinhamento** quando todos os itens abaixo forem verdadeiros:

- [ ] Problema, objetivo de negócio e critérios práticos de sucesso estão concretos e observáveis.
- [ ] Todos os perfis de usuário e stakeholders relevantes têm papéis e limites de responsabilidade claros.
- [ ] Todas as categorias aplicáveis de Regras de Negócio (cálculos, validações, permissões/alçadas, estados e **exceções/casos de borda**) foram sondadas e definidas sem termos vagos.
- [ ] Escopo **Dentro** e **Fora** está explicitamente delimitado e sem contradições com as regras de negócio.
- [ ] Restrições legais/operacionais e pontos de contato com sistemas/processos externos foram mapeados.
- [ ] Todos os blocos aplicáveis ao perfil selecionado (`Enxuto` ou `Completo`, mais o `Bloco Extra` se houver intenção de dispensar o PRD) foram cobertos.
- [ ] *(Se projeto convertido)* Todas as lacunas `CONV-xx` direcionadas ao `/spec-brd` e divergências de negócio apontadas na Seção 7 de `Docs/CONTEXTO_CONVERSAO.md` foram esclarecidas com o usuário.
- [ ] Nenhuma contradição ficou sem resolução e nenhum item **crítico** permanece sem resposta (ou, se depender de terceiros, o usuário já foi avisado de que o BRD ficará em status `Em Revisão` e bloqueado para aprovação até a definição).

---

## 4. Estrutura Padrão do `Docs/BRD.md`

O arquivo gerado deve seguir esta estrutura e utilizar **IDs rastreáveis** para que o PRD e o TRD referenciem decisões de negócio sem ambiguidade:

```markdown
# BRD — Business Requirements Document: [Nome do Projeto]

* **Versão:** 1.0
* **Data:** YYYY-MM-DD
* **Perfil do Projeto:** Enxuto | Completo
* **Origem:** Novo Projeto | Projeto Convertido (Docs/CONTEXTO_CONVERSAO.md)
* **Status:** Em Revisão | Aprovado

---

## 1. Resumo Executivo [Obrigatória]
Descrição curta (1 a 2 parágrafos) do contexto, problema e valor esperado.

## 2. Problema e Oportunidade [Obrigatória]
* **Situação Atual:** como o processo funciona hoje e quais são as dores.
* **Impacto do Problema:** custos, atrasos, erros ou oportunidades perdidas.

## 3. Objetivos de Negócio e Critérios de Sucesso [Obrigatória]
| ID | Objetivo | Indicador de Sucesso (KPI) | Meta / Referência |
| :--- | :--- | :--- | :--- |
| OBJ-01 | ... | ... | ... |

## 4. Perfis de Usuários e Stakeholders [Obrigatória]
| ID | Perfil / Papel | Tipo (Usuário / Stakeholder) | Principal Necessidade | Poder / Alçada |
| :--- | :--- | :--- | :--- | :--- |
| PER-01 | ... | ... | ... | ... |

## 5. Glossário de Domínio [Obrigatória no Completo — opcional no Enxuto]
| Termo / Conceito | Definição de Negócio | Sinônimos / Observação |
| :--- | :--- | :--- |
| ... | ... | ... |

## 6. Fluxo Macro do Processo (As-Is → To-Be) [Completo]
* **Gatilho de Início e Condição de Conclusão:** ...
* **Processo Atual (As-Is) e Gargalos:** ...
* **Processo Desejado (To-Be):** ...

## 7. Regras de Negócio [Obrigatória]
| ID | Categoria | Regra de Negócio | Exceções / Casos de Borda | Impacto / Observação |
| :--- | :--- | :--- | :--- | :--- |
| RN-01 | Cálculo / Validação / Permissão-Alçada / Estado / Política | ... | ... | ... |

## 8. Escopo de Negócio [Obrigatória]
### 8.1. Dentro do Escopo (Núcleo / MVP)
<!-- Em projetos convertidos, separar claramente o que já existe e permanece (Baseline) do que é Novo / Ajuste. -->
* ...

### 8.2. Fora do Escopo (Explícito)
* ...

### 8.3. Fases Futuras (Pós-MVP) [Completo]
* ...

### 8.4. Fluxo Principal e Entradas/Saídas [Condicional — obrigatório se dispensar PRD]
* **Fluxo Principal:** ...
* **Entradas Esperadas:** ...
* **Saídas / Resultados Esperados:** ...

## 9. Restrições de Negócio, Ecossistema e Conformidade [Obrigatória]
| ID | Tipo (Legal / Prazo / Orçamento / Operacional / Ecossistema) | Descrição |
| :--- | :--- | :--- |
| RES-01 | ... | ... |

## 10. Dados, Entradas/Saídas e Migração de Legado [Completo]
* **Entradas de Negócio e Origem:** ...
* **Saídas Obrigatórias (Relatórios, Comprovantes, Notificações):** ...
* **Migração de Dados Legados:** ...

## 11. Operação, Premissas, Dependências e Riscos [Completo]
* **Sazonalidade, Picos e Janelas Críticas:** ...
* **Auditoria, Rastreabilidade e Retenção de Dados:** ...
* **Estratégia de Virada (Rollout):** ...
* **Premissas:** ...
* **Dependências Externas:** ...
* **Riscos de Negócio e Mitigação:** ...

## 12. Dúvidas em Aberto e Decisões Pendentes [Obrigatória se houver itens]
| ID | Pendência `[A validar]` | Criticidade (Bloqueante / Não Bloqueante) | Responsável | Impacto |
| :--- | :--- | :--- | :--- | :--- |
| PEN-01 | ... | Bloqueante | ... | ... |

## 13. Aprovação e Encaminhamento [Obrigatória]
* **Aprovado por:** [Usuário] em YYYY-MM-DD
* **Fechamento de Conversão (se aplicável):** Todas as lacunas `CONV-xx` de `/spec-brd` resolvidas | Não aplicável (Novo Projeto)
* **Próxima etapa definida:** PRD Completo | PRD Enxuto | Avançar direto para TRD (justificativa obrigatória)
```

---

## 5. Critérios de Qualidade e Portão de Aprovação

Antes de marcar o `BRD.md` como **Aprovado** e atualizar `Docs/STATUS.md`, o agente deve validar rigorosamente este checklist:

- [ ] Não há decisões técnicas (linguagem, framework, banco) misturadas nas regras de negócio, salvo restrições legítimas de negócio (`RES-xx`).
- [ ] Todos os objetivos (`OBJ-xx`), perfis (`PER-xx`), regras (`RN-xx`) e restrições (`RES-xx`) possuem IDs únicos.
- [ ] Todas as categorias aplicáveis de Regras de Negócio foram investigadas, com **exceções e casos de borda** explícitos e sem termos vagos ou subjetivos.
- [ ] O que está **fora de escopo** está explicitamente registrado e livre de contradições com as regras de negócio.
- [ ] **Portão de bloqueio:** existem **zero** itens marcados como `Bloqueante` em aberto na Seção 12 (`[A validar]` crítico impede a aprovação do BRD até ser resolvido).
- [ ] *(Se projeto convertido)* Todas as lacunas `CONV-xx` com etapa alvo `/spec-brd` foram resolvidas (convertidas em `OBJ`/`PER`/`RN`/`RES`, descartadas com confirmação do usuário ou promovidas a `PEN-xx` — mantendo o bloqueio caso `Bloqueante`).
- [ ] Caso o projeto seja `Enxuto` e dispense o PRD, a rodada curta do Bloco Extra foi realizada, a Seção `8.4` está preenchida e a justificativa está registrada na Seção 13.
- [ ] O usuário revisou o arquivo `Docs/BRD.md` e aprovou explicitamente seu conteúdo.

### Decisão de Próximo Passo (PRD vs. TRD) e Handoff de Chats Separados
Após a aprovação explícita do BRD, o agente deve atualizar `Docs/STATUS.md` (registrando o status `Aprovado`, eventuais pendências não bloqueantes qualificadas como `BRD/PEN-xx` e o próximo comando pronto) e orientar a transição:
* **Caminho padrão:** executar `/encerrar` neste chat e **abrir um chat novo e limpo** acionando `/spec-prd` para detalhar jornadas, telas, funcionalidades e critérios de aceite no `Docs/PRD.md` (em modo Completo ou Enxuto).
* **Exceção permitida em projetos muito simples (Perfil Enxuto):** quando o projeto for um utilitário simples, automação direta ou escopo reduzido onde as funcionalidades já ficaram totalmente claras no BRD, o usuário pode optar por **dispensar o PRD** e seguir diretamente para `/spec-trd` em um chat novo. Para isso, o agente deve executar o **Bloco Extra (Verificação Curta)**, preencher a Seção `8.4` e registrar a decisão e a justificativa na Seção 13 do `BRD.md` e em `Docs/STATUS.md`.
* **Torre de Controle:** lembrar o usuário de que pode consultar o chat fixo `/init-projeto` a qualquer momento para acompanhar o progresso geral do projeto ou da conversão.
