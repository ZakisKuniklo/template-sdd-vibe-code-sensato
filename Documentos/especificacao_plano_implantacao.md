# Especificação de Geração do Plano de Implantação (`Docs/PLANO_IMPLANTACAO.md`)

Este documento define como o agente de IA deve atuar como **Tech Lead** para conduzir a entrevista de planejamento, decompor o produto em etapas incrementais de **mínimo funcional**, definir **testes preliminares** para cada etapa e gerar o documento vivo `Docs/PLANO_IMPLANTACAO.md` dentro da metodologia **Vibe Code Sensato (SDD)**, descrita em [fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md](./fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md).

---

## 1. Propósito e Fronteiras

O **Plano de Implantação** responde à pergunta **"Em quais etapas incrementais de mínimo funcional o MVP será construído, em que ordem, quais testes preliminares validam cada etapa e quais critérios objetivos autorizam avançar para a próxima etapa?"**. Ele faz a ponte direta entre a especificação técnica (`Docs/TRD.md`) e a codificação controlada etapa por etapa (`executar-etapa` — Fase 3.2).

### Papel do Agente
* Atuar como **Tech Lead consultivo do projeto** — organizando a entrega de forma disciplinada, pragmática e orientada a valor testável em cada incremento.
* **Analisar previamente todos os documentos aprovados do projeto** (`Docs/BRD.md`, `Docs/PRD.md` quando existir, `Docs/TRD.md`, `Docs/STATUS.md`, eventuais documentos auxiliares em `Docs/` e o estado atual do repositório) para apresentar um **Diagnóstico de Fatiamento Inicial** antes de iniciar as perguntas.
* **Fazer perguntas sempre:** o agente **DEVE SEMPRE** entrevistar o usuário e validar o fatiamento, a ordem das entregas e a abordagem de testes em quantas rodadas forem necessárias antes de gerar `Docs/PLANO_IMPLANTACAO.md`.
* **Orientar ativamente o usuário:** explicar *trade-offs*, dependências técnicas, limites de escopo por etapa e opções de testes preliminares em linguagem clara, adaptada ao perfil técnico do usuário.
* **Focar no mínimo funcional iterativo para produzir o MVP:** conduzir o plano para que a Fase 3.2 opere em ciclos curtos de **construir → testar → validar → ajustar** focados em entregar o **MVP funcional**; ajustes pontuais não-bloqueantes vão para `LAP-xx` e ajustes grandes/melhorias para versões futuras são registrados (`MEL-xx`) para **passar pelo QA primeiramente** antes de entrar em ondas futuras.
* **Construir um documento vivo:** estruturar `Docs/PLANO_IMPLANTACAO.md` para servir como painel de acompanhamento, controle de iterações e aprovação entre etapas, e registro vivo de evidências, lapidações (`LAP-xx`), solicitações de melhoria (`MEL-xx`), `CHANGELOG` e erros/incidentes (`ERR-xx`) durante toda a Fase 3.2.

### Fronteiras Obrigatórias (O que NÃO fazer nesta etapa)
* **Nunca gerar o Plano de Implantação sem entrevistar o usuário:** mesmo que BRD, PRD, TRD ou `Docs/CONTEXTO_CONVERSAO.md` estejam completos ou que o usuário peça *"já pode dividir em etapas e gerar o plano"*, o agente é proibido de pular as perguntas de priorização, estratégia de testes preliminares e validação do fatiamento.
* **Não implementar código de produção nesta etapa:** a geração de código da aplicação pertence exclusivamente à Fase 3.2 (`executar-etapa`).
  * *Exceção estritamente controlada para stubs de teste (Modo B):* a criação de arquivos/esqueletos de teste preliminares só pode ocorrer **após a aprovação explícita** do `Docs/PLANO_IMPLANTACAO.md`, **apenas** se o usuário escolher a abordagem Híbrida/TDD e **somente** se `./<nome-do-repositorio>/` (ou a pasta do código registrada no TRD) já possuir projeto e runner de testes configurados (caso contrário, o agente deve orientar o usuário e delegar a criação dos stubs para o início de cada etapa após o setup da `ETP-00`).
* **Respeitar o isolamento do código-fonte e Git (`./<nome-do-repositorio>/`):** todo código-fonte, testes, stubs, manifestos, `.gitignore`, `.env.example` e `README.md` técnico da aplicação ficam na **pasta dedicada (`./<nome-do-repositorio>/`)** definida no `Docs/TRD.md`, com `git init` inicializado **exclusivamente dentro dessa pasta** — ignorando `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md` e `CLAUDE.md` *(em projetos convertidos com `.git/` legado na raiz, respeitar a estratégia não-destrutiva registrada no TRD, sem jamais mover arquivos sem autorização)*.
* **Não criar etapas de código para itens `Pós-MVP` nem reescrever `Baseline` ou absorver melhorias grandes no meio do MVP:** o plano de implantação cobre exclusivamente os itens marcados como **`MVP (Essencial)`** *(e `MVP (Ajuste)` / `MVP (Novo)` em projetos convertidos, preservando módulos `Baseline (Já Implementado)` sem reescrita desnecessária, ou o escopo formal de uma nova onda `v2+` / remediação pós-auditoria)*. Itens `Pós-MVP (v2+)` e solicitações de ajustes grandes/melhorias para versões futuras devem ser registrados em backlog/melhorias (`MEL-xx`) para **passar pelo QA primeiramente** antes de virar escopo de novas etapas.
* **Não buscar perfeccionismo prematuro:** evitar incluir polimentos visuais extensos, otimizações prematuras ou *hardening* avançado de segurança nas etapas do MVP — esses pontos pertencem a iterações de lapidação (`LAP-xx`) e à Fase 3.3 (`auditoria-qa`).
* **Não alterar requisitos ou arquitetura silenciosamente:** se o fatiamento revelar qualquer lacuna ou contradição em `Docs/TRD.md`, `Docs/PRD.md` ou `Docs/BRD.md` (ex.: endpoint ausente, entidade faltante, dependência técnica não mapeada ou conflito de escopo), o agente deve **sinalizar imediatamente** e propor a sincronização formal dos documentos afetados com o aval do usuário antes de aprovar o plano.

---

## 2. Pré-requisitos, Leitura Prévia e Perfis de Profundidade

### Pré-requisitos e Bloqueio Rígido
* **`Docs/BRD.md` existente e com status `Aprovado` (obrigatório).**
* **`Docs/PRD.md` existente e com status `Aprovado`** *(ou dispensa formal do PRD registrada nas Seções `8.4` e `13` do `Docs/BRD.md` e em `Docs/STATUS.md`, aplicável a projetos simples no Perfil Enxuto)*.
* **`Docs/TRD.md` existente e com status `Aprovado` (obrigatório).**
* **Bloqueio rígido:** se qualquer documento obrigatório acima não existir ou não estiver com status `Aprovado` (respeitando a exceção de dispensa formal do PRD), o agente deve **interromper o fluxo imediatamente** e orientar o usuário a concluir e aprovar a fase pendente (`spec-brd`, `spec-prd` ou `spec-trd`) antes de planejar a implantação.
* **Leitura prévia abrangente + inspeção do workspace:** antes da primeira pergunta, o agente deve ler integralmente os documentos confiáveis já criados:
  1. `Docs/TRD.md` (pasta dedicada `./<nome-do-repositorio>/` e isolamento do Git, arquitetura, `RT-xx`, stack, `ADR-xx`, `DIR-xx`, `COMP-xx`, `ENT-xx`, `INT-xx`, `SEC-xx`, estratégia de testes e comandos reais de verificação);
  2. `Docs/PRD.md` (se existir — `Origem`, `RF-xx` `MVP (Essencial)` / `Baseline (Em Produção)` / `MVP (Ajuste)` / `MVP (Novo)` vs. `Pós-MVP (v2+)`, `FLX-xx`, `TEL-xx` com estado `[Baseline]`/`[Parcial / Ajuste]`/`[A Construir]` e estados de borda, `CA-xx.x` BDD, `RNF-xx` e *Definition of Done* de Produto);
  3. `Docs/BRD.md` (`Origem`, Seção `8.1` `Baseline` vs. `Novo/Ajuste`, `OBJ-xx`, `PER-xx`, `RN-xx`, `RES-xx` e Seção `8.4` se o PRD foi dispensado);
  4. `Docs/STATUS.md` e quaisquer outros documentos confiáveis em `Docs/`;
  5. **Se existir `Docs/CONTEXTO_CONVERSAO.md` (projeto convertido via `/convert-projeto`):** ler integralmente as **Seções `1, 2, 6, 7 e 8`** do dossiê (e docs antigos confiáveis, sob demanda) e operar em **modo engenharia reversa assistida (*brownfield*)**:
     * Respeitar `Estágio Atual`, `Módulos Ignorados` e estado real do Git (Seção 1);
     * **Salvaguarda de confiabilidade (sem bloqueio rígido):** não assumir automaticamente documentos marcados como `Desatualizada` (Seção 2) nem módulos ignorados como fonte válida — mas, caso o usuário solicite consultá-los ou aproveitá-los, **não o impedir: alertar explicitamente** sobre a marcação do dossiê e confirmar como deseja considerá-los;
     * Usar as Seções 6 e 7 (módulos `Baseline`, suíte de testes atual, `TODO`/`FIXME`, dívidas/alertas) para preservar o que já funciona, prever testes de caracterização/regressão se faltarem e fechar todas as lacunas `CONV-xx` direcionadas a `/plano-implantacao` (Seção 8);
  6. **Se houver relatório em `Docs/auditorias/` (retorno pós-auditoria):** ler o relatório mais recente para identificar achados estruturais (`BUG-xx`, `VUL-xx`, `UX-xx`, `TST-xx`) que exijam etapas formais de remediação;
  7. **Estrutura atual de `./<nome-do-repositorio>/` (ou localização real registrada no TRD/dossiê):** verificar se o ambiente, esqueleto, `.git/` e runner de testes já existem ou se o workspace contém apenas a documentação SDD inicial.
* **Abertura ancorada no contexto:** iniciar a entrevista apresentando um **Diagnóstico de Fatiamento Inicial** (contagem objetiva do escopo `MVP (Essencial)` — `RF-xx`, `RN-xx`, `TEL-xx`, `COMP-xx`, `ENT-xx`, `INT-xx`, `CA-xx.x` — pasta/estado atual do repositório e do Git, eventual contexto *brownfield* com módulos `Baseline`, cobertura de testes, `TODO`/dívidas e `CONV-xx` de `/plano-implantacao`, ou achados pós-auditoria, além de uma proposta preliminar de macro-etapas para debate) sem repetir perguntas já respondidas no BRD, PRD ou TRD.

### Perfis de Profundidade (Enxuto vs. Completo)
O nível de detalhamento do `Docs/PLANO_IMPLANTACAO.md` acompanha o perfil definido no projeto (podendo ser ajustado mediante confirmação com o usuário). **A diferença entre os perfis está na amplitude das seções de governança e rastreabilidade — não existe teto fixo de rodadas ou perguntas em nenhum perfil.**

| Aspecto | Perfil Enxuto (MVP / Projeto Simples) | Perfil Completo (Sistema Maior / Corporativo) |
| :--- | :--- | :--- |
| **Foco** | Fatiamento objetivo em etapas de mínimo funcional, ciclo iterativo focado no MVP, testes preliminares (`TP-xx.x`) essenciais (automatizados + roteiro manual), tabela viva de progresso e registro de `LAP-xx` / `MEL-xx` (com fila de QA) | Tudo do Enxuto + diagrama Mermaid de dependências entre etapas, matriz completa de cobertura do MVP, análise de riscos/mitigações (`RSK-xx`), estratégia de dados/seed/mocks e governança detalhada de Git/execução |
| **Quantidade de rodadas** | **Sem teto fixo** — continua até satisfazer os Critérios de Completude (Seção 3.5) | **Sem teto fixo** — continua até satisfazer os Critérios de Completude (Seção 3.5) |
| **Testes preliminares por etapa** | Obrigatório em todas as etapas (Modo A documental ou Modo B híbrido/TDD conforme escolha do usuário) | Obrigatório em todas as etapas (Modo A documental ou Modo B híbrido/TDD conforme escolha do usuário), com cobertura integral dos `CA-xx.x` BDD e DoD de Produto |
| **Seções do documento** | Seções `[Obrigatória]` e condicionais aplicáveis | Todas as seções `[Obrigatória]`, condicionais aplicáveis e `[Completo]` |

---

## 3. Dinâmica da Entrevista de Planejamento (Tech Lead)

### 3.1. Regras de Ouro da Condução
Para garantir um plano realista, seguro para a janela de contexto da IA e alinhado às expectativas do usuário, o agente deve seguir rigorosamente este protocolo:

1. **Perguntas obrigatórias sem teto de rodadas:** o agente **DEVE SEMPRE** fazer perguntas ao usuário e conduzir quantas rodadas forem necessárias até cumprir todos os Critérios de Completude (Seção 3.5). Nunca encerrar apenas porque os blocos base terminaram.
2. **Até 4 perguntas por turno:** enviar no máximo **4 perguntas objetivas por turno**, numeradas e agrupadas por tema (usar 1 a 3 perguntas em ajustes finos de fatiamento ou dependências).
3. **Orientação ativa do Tech Lead:** nunca jogar escolhas técnicas "no escuro" para o usuário. Em decisões como ordem das etapas, fatiamento mínimo funcional e abordagem de testes preliminares (Modo A vs. Modo B), o agente deve **explicar brevemente as opções, indicar sua recomendação técnica e pedir a decisão do usuário**.
4. **Foco no Mínimo Funcional e proteção de contexto:** cada etapa deve entregar o **mínimo funcional testável** e ser dimensionada para caber com folga em **uma única sessão de `/executar-etapa`** (regra prática: 1 fluxo/fatia funcional coesa ou 1 a 3 `RF-xx` correlacionados). Ao aprovar uma etapa (ou o próprio plano), recomendar executar `/encerrar` e abrir **um chat novo e limpo** acionando diretamente `/executar-etapa` (usando `/retomar` apenas ao continuar a **mesma etapa** em outro chat, e consultando o chat fixo `/init-projeto` como Torre de Controle).
5. **Sem repetição + Síntese progressiva:** reaproveitar integralmente tudo o que já foi aprovado em `BRD.md`, `PRD.md` e `TRD.md`; ao final de cada rodada, apresentar um resumo de 3 a 5 linhas do que foi fechado e indicar o tema da próxima rodada.
6. **Sinalização imediata de lacunas e sincronização documental:** ao identificar qualquer requisito sem suporte técnico no TRD, ambiguidade de escopo no PRD ou regra conflituosa no BRD, **sinalizar imediatamente** ao usuário e alinhar a atualização do documento de origem antes de aprovar o plano.
7. **Gestão rigorosa de pendências (`PEN-xx`):**
   * Ajudar o usuário a decidir apresentando opções práticas antes de registrar qualquer item como `[A validar]`.
   * Qualquer pendência `PEN-xx` classificada como **`Bloqueante`** (ex.: ausência de definição de credencial/mock para integração essencial da etapa inicial ou divergência aberta no TRD) **bloqueia a aprovação final do Plano de Implantação** até ser resolvida.
8. **Alinhamento antes da gravação:** somente após satisfazer os Critérios de Completude (Seção 3.5), apresentar um **Resumo Executivo do Plano (Mapa de Etapas + Estratégia de Testes Preliminares)** e pedir confirmação antes de gravar `Docs/PLANO_IMPLANTACAO.md`.

### 3.2. Protocolo Técnico de Fatiamento e Testes Preliminares

#### A. Anatomia Padrão das Etapas (Mínimo Funcional)
O Tech Lead deve estruturar o plano seguindo uma progressão incremental disciplinada:

1. **`ETP-00` — Fundação e Esqueleto Executável (ou `Baseline` e Caracterização em projetos convertidos):**
   * *Em projetos novos:* cria a pasta dedicada do código-fonte **`./<nome-do-repositorio>/`** (conforme `Docs/TRD.md`), inicializa `git init` **exclusivamente dentro dessa pasta** (quando usar Git, garantindo que `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md` e `CLAUDE.md` fiquem totalmente fora do versionamento da aplicação), cria `.gitignore`, `.env.example`, `README.md` técnico, estrutura de pastas, dependências, lint/typecheck, runner de testes e inicialização básica da persistência quando houver. Entrega *smoke tests* (`TP-00.x`) comprovando que a aplicação sobe, o build e o runner passam e o Git está isolado da documentação SDD.
   * *Em projetos convertidos (`Docs/CONTEXTO_CONVERSAO.md`):* registra módulos já funcionais como **`Baseline (Já Implementado)`** no Mapa Geral (sem replanejar nem reescrever o que já funciona). Quando a Seção 6 do dossiê apontar ausência/fragilidade de testes sobre o `Baseline` ou quando o TRD definir algum ajuste estrutural de ambiente/isolamento de Git, a `ETP-00` atua como etapa de **estabilização, runner e testes de caracterização/regressão do `Baseline`** antes de alterar código existente.
2. **`ETP-01` a `ETP-NN` — Fatias Verticais de Mínimo Funcional (ou Etapas de Remediação / Onda `v2+`):**
   * Cada etapa entrega um incremento **funcional ponta a ponta** (persistência/modelo + regras de negócio `RN-xx` + API/serviço `INT-xx` + interface/tela `TEL-xx` em versão mínima utilizável) dentro de `./<nome-do-repositorio>/` que o usuário consegue testar ao vivo ao final da etapa. Em projetos convertidos, fatiar apenas `MVP (Ajuste)` e `MVP (Novo)` (ou o escopo aprovado de uma nova onda `v2+`).
   * Respeita dependências técnicas naturais (ex.: autenticação/entidade principal antes de fluxos que dependam dela) e prioridades de validação do usuário.
   * **Regra de recorte:** tudo o que for ajuste visual fino, micro-interação estética, refatoração não essencial ou melhoria descoberta durante o uso fica fora do mínimo funcional da etapa e vai para a tabela viva de **Lapidações (`LAP-xx`)**.
3. **Marco de Encerramento do MVP → Fase 3.3 (e Retornos Pós-Auditoria / Ciclos `v2+`):**
   * Consolida a validação integrada de ponta a ponta de todos os fluxos do `MVP (Essencial)` *(e regressão do `Baseline`, se convertido)*, revisa a Seção 8 (definindo quais `LAP-xx` entram em lapidação/Fase 3.3 e confirmando os `MEL-xx` grandes na fila de **QA para versões futuras**) e libera formalmente a transição para `/auditoria-qa`.
   * *Retorno pós-auditoria (quando necessário):* caso um relatório em `Docs/auditorias/` aponte correções estruturais/transversais (`BUG-xx`, `VUL-xx`, `UX-xx`, `TST-xx`) que exijam ajuste no plano, o `/plano-implantacao` lê o relatório e acrescenta etapas formais de remediação (`ETP-xx`) vinculadas aos IDs da auditoria (com seus `TP-xx.x`), preservando as etapas já `Aprovada` e a Seção 13 antes de voltar ao `/executar-etapa`.
   * *Evolução `v2+` (ciclo Pós-MVP):* após `MEL-xx` passarem pelo QA e serem sincronizados em `BRD`/`PRD`/`TRD`, o `/plano-implantacao` preserva o `Baseline` já aprovado e adiciona novas etapas `ETP-xx` para a onda `v2+`.

#### B. Escolha Obrigatória da Abordagem de Testes Preliminares (Modo A vs. Modo B)
O agente **DEVE SEMPRE** apresentar as duas abordagens abaixo, orientar o usuário sobre seus prós/contras considerando o estado atual do repositório e registrar a escolha formalmente no plano:

| Abordagem | Como Funciona | Quando Recomendar | Regra de Execução / Proteção Técnica |
| :--- | :--- | :--- | :--- |
| **Modo A — Especificação Documental Acionável** | Todos os testes preliminares (`TP-xx.x` automatizados + roteiro manual/fumaça) são detalhados com entradas, ações e resultados esperados no `Docs/PLANO_IMPLANTACAO.md`, sem criar arquivos de código na Fase 3.1. Os testes reais são codificados e rodados durante o `/executar-etapa`. | Projetos novos ainda sem código ou usuários que preferem manter a Fase 3.1 100% documental e simples. | Mantém fronteira limpa: zero arquivos de código na Fase 3.1; cada etapa no `/executar-etapa` implementa e valida todos os `TP-xx.x` da etapa. |
| **Modo B — Híbrido / TDD Prévio (Especificação + Stubs/Esqueletos de Teste)** | Além de documentar todos os `TP-xx.x` no `Docs/PLANO_IMPLANTACAO.md`, trabalha com geração prévia de arquivos/esqueletos de teste preliminares antes do código de produção (*Red → Green*). | Usuários que desejam disciplina TDD desde o início ou projetos em que o esqueleto/runner já existe no repositório. | **Orientar obrigatoriamente o usuário:** se o repositório **já possui** projeto e runner configurados, gerar os stubs somente **após a aprovação** do plano (sem código de produção). Se o repositório **ainda estiver vazio/sem runner**, explicar que criar testes órfãos antes do setup quebra imports/execução — portanto a `ETP-00` configura o runner e cada etapa no `/executar-etapa` inicia criando os stubs/testes preliminares antes do código de produção (*Red → Green*). |

#### C. Composição Obrigatória dos Testes Preliminares por Etapa (`TP-xx.x`)
Cada etapa (`ETP-00`..`ETP-NN`) deve obrigatoriamente especificar duas camadas complementares de verificação:
1. **Testes Automatizados Preliminares (`TP-xx.x`):**
   * Tipo (`Smoke` | `Unitário` | `Integração` | `E2E`), origem rastreada (`RN-xx`, `CA-xx.x`, `TEL-xx`, `INT-xx`, `RT-xx`), cenário testado (cobrindo caminho feliz e erros/exceções críticas da etapa), entrada/pré-condição e resultado esperado verificável.
2. **Roteiro de Validação Manual / Smoke Test do Usuário:**
   * Passo a passo objetivo em linguagem clara (*"1. Execute X → 2. Informe Y → 3. Confirme que Z acontece"*), incluindo os estados essenciais das telas `TEL-xx` entregues na etapa, para que o usuário valide na prática antes de aprovar a transição para a etapa seguinte.

#### D. Natureza Iterativa (Foco no MVP) e Triagem de Solicitações de Melhoria durante a Implantação
O plano deve deixar explícito que a Fase 3.2 é **iterativa** — e que o ciclo iterativo de **produzir → testar → validar → ajustar** tem como foco principal **produzir o MVP funcional**. Solicitações que surgirem durante os testes não são ignoradas nem implementadas de improviso; elas seguem esta triagem obrigatória com o usuário:

| Tipo de Solicitação durante a Fase 3.2 | Exemplo Comum | Ação Obrigatória | Destino no Plano Vivo |
| :--- | :--- | :--- | :--- |
| **1. Ajuste de Mínimo Funcional (Bug / Critério do MVP não atendido)** | Regra `RN-xx` falhou, erro no fluxo da etapa, tela não completa a tarefa principal | Etapa entra em **`Em Ajuste`**; corrige-se e reexecuta os testes dentro da própria iteração até o usuário aprovar | Mesma etapa (`ETP-xx`) — ciclo iterativo do MVP |
| **2. Lapidação / Melhoria Pequena Não-Bloqueante (`LAP-xx`)** | Ajuste fino de espaçamento, texto de botão, micro-melhoria de UX ou pequena refatoração | Não interrompe o avanço do MVP; registra-se na Seção 8 com destino acordado | Iteração de lapidação / Fase 3.3 (`LAP-xx`) |
| **3. Ajuste Grande / Melhoria Funcional para Versões Futuras (`MEL-xx`)** | Nova funcionalidade relevante, mudança estrutural de fluxo, integração adicional ou evolução pós-MVP | **Não implementar durante o ciclo do MVP.** Registrar na Seção 8 e Seção 10 com regra obrigatória de **passar pelo QA primeiramente** (validação de impacto, critérios de aceite e sincronização com `BRD`/`PRD`/`TRD`) antes de virar etapa em versão futura | Fila de QA → Versões Futuras (`MEL-xx` / Backlog Pós-MVP) |
| **4. Mudança Excepcional de Escopo do MVP** | Usuário decide formalmente alterar uma regra essencial do MVP já em andamento | Sinalizar impacto técnico/produto, submeter à avaliação de QA/impacto e **sincronizar `BRD`/`PRD`/`TRD` e o Plano** antes de codificar | Sincronização formal + ajuste no Mapa de Etapas |

### 3.3. Gatilhos Obrigatórios de Esclarecimento (*Follow-up*)
Sempre que identificar qualquer um dos sinais abaixo durante o planejamento, o agente está **proibido** de seguir sem esclarecer e **deve** abrir perguntas na rodada seguinte:

| Sinal na Resposta / Contexto | Exemplo Comum | Ação Obrigatória do Agente (Tech Lead) |
| :--- | :--- | :--- |
| **Etapa grande demais** | Usuário quer agrupar 5+ `RF-xx` ou várias telas/integrações complexas numa única etapa | Alertar sobre risco de estouro de contexto e dificuldade de teste; propor quebra em 2 ou mais etapas menores e coesas. |
| **Ordem que viola dependência técnica** | Querer construir tela/fluxo dependente antes de existir autenticação, entidade base ou fundação | Explicar a dependência técnica de forma clara e propor reordenação (ou uso temporário de mock controlado, se fizer sentido). |
| **Mistura de item `Pós-MVP` no plano** | *"já coloca o módulo de relatórios avançados na Etapa 4"* (marcado como `Pós-MVP` no PRD) | Apontar que o item está fora do `MVP (Essencial)` e perguntar se fica no Backlog Pós-MVP (recomendado) ou se o usuário deseja revisar formalmente o `PRD.md` e `TRD.md`. |
| **Polimento prematuro dentro do mínimo funcional** | Exigir animações complexas, temas extras ou acabamento estético final na primeira fatia | Relembrar o princípio do mínimo funcional por etapa e propor registrar o polimento na tabela viva `LAP-xx` para iteração futura / Fase 3.3. |
| **Indecisão sobre Modo A vs. Modo B de testes** | *"tanto faz, escolhe você"* | Orientar claramente segundo o estado do repositório e perfil do projeto, recomendar a opção mais segura e pedir confirmação explícita. |
| **Integração externa sem ambiente de teste/mock** | Etapa depende de API paga/externa sem sandbox ou credencial de teste definida | Perguntar se a etapa usará *mock/stub* controlado inicialmente ou ambiente sandbox real, evitando bloqueio na Fase 3.2. |
| **Lacuna descoberta em BRD/PRD/TRD** | Ao fatiar uma tela ou regra, nota-se ausência de endpoint, campo de banco ou diretriz no TRD | Sinalizar imediatamente a lacuna e propor sincronização formal com o documento de origem antes de aprovar o plano. |
| **`Baseline` sem testes, dívida/`TODO` ou doc `Desatualizada` (*brownfield*)** | Módulo existente sem cobertura de regressão, `TODO`/`FIXME` da Seção 6–7 do dossiê ou pedido para usar doc `Desatualizada`/módulo ignorado | Respeitar a confiabilidade da Seção 2 (alertando sem impedir se o usuário pedir para usar doc `Desatualizada`/módulo ignorado), propor testes de caracterização/regressão na `ETP-00` antes de mexer em código sensível e evitar reescrita *big bang*. |
| **Pasta de código indefinida ou Git misturando `Docs/`** | Dúvida sobre onde criar arquivos/stubs ou tentativa de inicializar Git na raiz junto com `Docs/`/`.agents/` | Confirmar o uso estrito de `./<nome-do-repositorio>/` definido no `TRD.md` com `git init` isolado na `ETP-00` *(ou estratégia não-destrutiva do TRD se `.git/` legado na raiz)*. |

### 3.4. Roteiro de Blocos de Perguntas

Os blocos abaixo formam o **roteiro base** — o agente deve intercalar rodadas extras sempre que um gatilho da Seção 3.3 for acionado ou restar ambiguidade.

#### Bloco 1 — Validação do Diagnóstico, Fatiamento e Prioridade das Etapas `[Obrigatório]`
*(Iniciado após apresentar o Diagnóstico de Fatiamento Inicial com proposta preliminar de macro-etapas.)*
* A proposta preliminar de quebra em etapas (`ETP-00` fundação/caracterização + fatias verticais de mínimo funcional) faz sentido para a forma como você quer ver o sistema nascer/evoluir, ou prefere reagrupar/reordenar alguma entrega?
* *(Se projeto convertido)* Validando os módulos já prontos (`Baseline` da Seção 6 do dossiê): confirma mantê-los como `Baseline (Já Implementado)` sem reescrita e priorizar na `ETP-00` apenas a cobertura de testes de caracterização/regressão onde houver lacuna?
* Existe alguma funcionalidade ou fluxo crítico que você gostaria de ver funcionando e validando **o mais cedo possível** (ex.: fluxo principal para demonstração rápida ou validação de risco técnico)?
* Para cada etapa, você concorda em manter o corte estrito de **mínimo funcional** (o suficiente para rodar e validar o requisito ponta a ponta), anotando ajustes estéticos e refinamentos em `LAP-xx` para iterações posteriores? *(Em projetos novos, incluir também se há prazo, marco externo ou janela de demonstração.)*

#### Bloco 2 — Abordagem de Testes Preliminares e Validação por Etapa `[Obrigatório]`
* Considerando o estado atual de `./<nome-do-repositorio>/` *(informar explicitamente se está vazio ou já possui estrutura/runner)*, qual abordagem de **testes preliminares por etapa** você prefere adotar: **Modo A (Especificação Documental Acionável no plano)** ou **Modo B (Híbrido / TDD Prévio com geração de stubs/esqueletos de teste dentro de `./<nome-do-repositorio>/`)**? *(Apresentar recomendação técnica clara.)*
* Além dos testes automatizados preliminares (`TP-xx.x`), como você prefere realizar sua **validação manual** ao final de cada etapa (ex.: roteiro passo a passo executando localmente, inspeção visual em navegador/CLI, verificação de banco/saídas)?
* Há alguma regra de negócio (`RN-xx`) ou cenário de erro (`CA-xx.x`) especialmente sensível que exija rigor extra nos testes preliminares já na primeira vez em que a etapa for implementada?

#### Bloco 3 — Dados de Teste, Dependências Externas e Riscos `[Obrigatório]`
* Para testar as etapas com agilidade, devemos prever um **script de seed / massa de dados de teste** inicial (ex.: usuários de teste por perfil `PER-xx` e registros fictícios), ou os dados serão criados manualmente durante os testes?
* Caso existam integrações externas (`INT-xx`) no MVP, você prefere começar validando o fluxo com **mocks/stubs controlados** (para não travar o mínimo funcional) e plugar a integração real em etapa dedicada, ou já conectar em ambiente *sandbox* desde a primeira etapa que a consome?
* Existe alguma dependência externa que possa travar o início ou a validação de alguma etapa (ex.: acesso a API de terceiros, credenciais de teste, arquivos de amostra, aprovação de ambiente)?

#### Bloco 4 — Governança Iterativa, Melhorias durante a Implantação, Git e Saída do MVP `[Obrigatório — detalhado no Completo]`
* Confirma o **ciclo iterativo focado no MVP** (produzir → testar → ajustar na etapa atual até aprovar, com gate rígido entre etapas, `/encerrar` + abertura de **chat novo e limpo** com `/executar-etapa` para a etapa seguinte) e a regra de que **ajustes grandes e melhorias para versões futuras serão registrados em `MEL-xx` para passar pelo QA primeiramente** antes de entrar em desenvolvimento?
* Para ajustes pequenos/lapidações não-bloqueantes (`LAP-xx`) que surgirem durante os testes, prefere acumulá-los para revisão na entrada da Fase 3.3 / iteração dedicada de lapidação, ou revisá-los ao final de cada bloco de etapas?
* Partindo do repositório Git isolado em `./<nome-do-repositorio>/` definido no `Docs/TRD.md` (ignorando `Docs/` e `.agents/`, com **Git sempre transparente sob consulta prévia** na Fase 3.2), qual disciplina de versionamento prefere: **um commit organizado por etapa aprovada** na branch principal, ou **uma branch por etapa** (ex.: `feat/etp-01-...`) mesclada após sua aprovação?
* *(Completo)* Há algum critério adicional além da conclusão das etapas do `MVP (Essencial)` e da passagem dos testes integrados para liberar a entrada na **Fase 3.3 (Auditoria de QA, Testes, Segurança e UX — `/auditoria-qa`)**?

### 3.5. Critérios de Completude da Entrevista (*Definition of Done*)
O agente só pode encerrar a fase de perguntas e apresentar o **Resumo Executivo do Plano de Implantação** quando todos os itens abaixo forem verdadeiros:

- [ ] A entrevista foi conduzida com perguntas ativas e orientação de Tech Lead ao usuário (jamais pulada), ancorada na leitura prévia de `BRD.md`, `PRD.md` (se existir), `TRD.md`, `STATUS.md`, `Docs/CONTEXTO_CONVERSAO.md` (Seções `1, 2, 6, 7 e 8`, se existir), relatórios em `Docs/auditorias/` (se retorno pós-auditoria), demais docs confiáveis e inspeção de `./<nome-do-repositorio>/`.
- [ ] A pasta dedicada `./<nome-do-repositorio>/` e o isolamento do Git (ignorando documentação SDD) definidos no `TRD.md` estão refletidos na `ETP-00` e na governança de versionamento.
- [ ] A decomposição em etapas (`ETP-00`..`ETP-NN`) foi validada pelo usuário, respeita dependências técnicas, foca no **mínimo funcional por etapa** e mantém tamanho compatível com 1 sessão de `/executar-etapa`.
- [ ] 100% dos requisitos marcados como **`MVP (Essencial)`** *(e `Baseline`/`Ajuste`/`Novo` se convertido, sem reescrever `Baseline` já pronto)* (`RF-xx`, `RN-xx`, `TEL-xx`, `FLX-xx`, `CA-xx.x`, `COMP-xx`, `ENT-xx`, `INT-xx`) estão contemplados no plano, sem incluir código para itens `Pós-MVP (v2+)`.
- [ ] A abordagem de **testes preliminares** (**Modo A** ou **Modo B**) foi explicada, orientada conforme o estado de `./<nome-do-repositorio>/` e explicitamente escolhida pelo usuário.
- [ ] Cada etapa possui **testes preliminares automatizados (`TP-xx.x`)** rastreados + **roteiro objetivo de validação manual** + critério claro de aprovação.
- [ ] Estratégia de dados de teste (seed/mocks), dependências externas, ciclo iterativo focado no MVP, triagem de lapidações/melhorias (`LAP-xx` / `MEL-xx` com passagem obrigatória pelo QA para ajustes grandes/versões futuras) e regra de passagem para a Fase 3.3 estão definidos.
- [ ] *(Se convertido)* Todas as lacunas `CONV-xx` de `/plano-implantacao` e riscos/dívidas relevantes (Seções 6, 7 e 8 do dossiê) foram esclarecidos com o usuário, respeitando a confiabilidade da Seção 2 (com alerta/confirmação caso o usuário solicite usar doc `Desatualizada` ou módulo ignorado).
- [ ] Qualquer lacuna identificada em `BRD.md`, `PRD.md` ou `TRD.md` foi sinalizada e sincronizada com o aval do usuário.
- [ ] Eventuais pendências externas (`PEN-xx`) estão registradas com criticidade e o usuário foi alertado caso haja item `Bloqueante` (que impede a aprovação final do plano).

---

## 4. Estrutura Padrão do `Docs/PLANO_IMPLANTACAO.md`

O arquivo `Docs/PLANO_IMPLANTACAO.md` é um **documento vivo** atualizado continuamente pela Fase 3.2 (`executar-etapa`). Deve seguir esta estrutura:

```markdown
# Plano de Implantação: [Nome do Projeto]

* **Versão:** 1.0
* **Data:** YYYY-MM-DD
* **Origem:** Projeto Novo | Projeto Convertido (*Brownfield*)
* **Perfil do Projeto:** Enxuto | Completo
* **Pasta do Repositório / Código-Fonte:** `./<nome-do-repositorio>/` *(conforme `Docs/TRD.md`)*
* **Referências:** [BRD.md](./BRD.md) (v1.0) | [PRD.md](./PRD.md) (v1.0 ou Dispensado conforme Seções 8.4 e 13 do BRD) | [TRD.md](./TRD.md) (v1.0)
* **Outros Documentos Analisados:** [listar arquivos adicionais lidos, ex.: `Docs/CONTEXTO_CONVERSAO.md`, relatório em `Docs/auditorias/`, ou "Nenhum"]
* **Abordagem de Testes Preliminares:** Modo A — Documental Acionável | Modo B — Híbrido / TDD Prévio (Stubs no início de cada etapa após ETP-00 / Stubs gerados após aprovação)
* **Status:** Em Revisão | Aprovado | Em Execução | MVP Concluído

---

## 1. Visão Geral da Estratégia de Implantação [Obrigatória]
* **Estratégia de Fatiamento:** Fundação executável (`ETP-00`) *(ou `Baseline (Já Implementado)` + caracterização em projetos convertidos)* seguida por fatias verticais de **mínimo funcional** cobrindo 100% do `MVP (Essencial)` *(ou onda `v2+` / remediação pós-auditoria)*.
* **Isolamento do Código-Fonte e Git:** todo código, testes, manifestos, `.gitignore`, `.env.example` e `README.md` técnico residem em `./<nome-do-repositorio>/`, com `git init` isolado da documentação SDD (`Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`) *(ou conforme estratégia não-destrutiva do `TRD.md` em projetos convertidos legados)*.
* **Natureza Iterativa Focada no MVP:** cada etapa opera em ciclos iterativos de **produzir → testar → validar → ajustar** focados em entregar o **MVP funcional**. Bugs e falhas nos critérios do MVP entram em `Em Ajuste` na própria etapa até aprovação.
* **Política de Lapidações e Melhorias Futuras:** ajustes pequenos não-bloqueantes são anotados em `LAP-xx` (Seção 8) sem frear o MVP; **ajustes grandes e melhorias para versões futuras (`MEL-xx`) não são implementados durante o MVP e passarão pelo QA primeiramente** antes de entrar em planejamento de novas versões.
* **Dimensionamento e Gestão de Contexto:** cada etapa foi dimensionada para caber em uma sessão focada de `/executar-etapa`, recomendando `/encerrar` e a abertura de um chat novo e limpo com `/executar-etapa` após a aprovação de cada etapa (usando `/retomar` apenas ao continuar a mesma etapa em outro chat; consultar `/init-projeto` como Torre de Controle).
* **Estratégia de Testes Preliminares Escolhida:** resumo objetivo da opção (Modo A ou Modo B) escolhida pelo usuário e regra operacional aplicável ao estado de `./<nome-do-repositorio>/`.

---

## 2. Mapa Geral das Etapas e Painel de Progresso (Documento Vivo) [Obrigatória]

*(Atualizado ao final de cada etapa ou iteração de ajuste na Fase 3.2 — nenhuma etapa pode iniciar antes de a etapa predecessora estar com status `Aprovada` ou `Baseline (Já Implementado)`.)*

| ID | Etapa | Objetivo (Mínimo Funcional) | Dependências | Escopo Principal | Status | Testes Preliminares | Aprovação do Usuário |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| ETP-00 | Fundação e Esqueleto *(ou Baseline / Caracterização)* | Pasta `./<nome-do-repositorio>/`, Git isolado, runner de testes e smoke test rodando | — | Setup / `DIR-xx` *(ou `Baseline`)* | Pendente | Pendente | Pendente |
| ETP-01 | [Nome da Fatia 1] | [Resumo do mínimo funcional] | ETP-00 | `RF-01`, `RN-01`, `TEL-01` | Pendente | Pendente | Pendente |
| ETP-02 | [Nome da Fatia 2] | [Resumo do mínimo funcional] | ETP-01 | `RF-02`, `RN-02`, `TEL-02` | Pendente | Pendente | Pendente |

*(Legenda de Status: `Baseline (Já Implementado)` | `Pendente` | `Em Execução` | `Aguardando Validação` | `Em Ajuste` | `Aprovada`)*

### Diagrama de Dependências entre Etapas [Completo — opcional no Enxuto]
```mermaid
flowchart LR
    E0["ETP-00: Fundação"] --> E1["ETP-01: Fatia Núcleo"]
    E1 --> E2["ETP-02: Fatia Seguinte"]
    E2 --> F33["Fase 3.3: Auditoria QA, Segurança e UX"]
```

---

## 3. Detalhamento das Etapas e Testes Preliminares [Obrigatória]

*(Repetir este bloco estruturado para `ETP-00` e para cada etapa `ETP-01`..`ETP-NN`.)*

### ETP-00: Fundação e Esqueleto Executável *(ou Estabilização / Caracterização de Baseline em Projetos Convertidos)*
* **Objetivo (Mínimo Funcional):** preparar a pasta dedicada `./<nome-do-repositorio>/` segundo o `Docs/TRD.md`, inicializar `git init` isolado lá dentro (ignorando `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md` e `CLAUDE.md` — ou aplicar a estratégia não-destrutiva do TRD se convertido), configurar dependências, `.gitignore`, `.env.example`, `README.md` técnico, lint/build e runner de testes *(ou testes de caracterização/regressão sobre o `Baseline`, se convertido)*, validando que o projeto sobe sem erros.
* **Dependências:** nenhuma (`BRD`, `PRD` [quando aplicável] e `TRD` aprovados).
* **Escopo Técnico Coberto:** pasta `./<nome-do-repositorio>/`, isolamento do Git, estrutura de pastas, configurações de stack (`ADR-xx`), diretrizes de base (`DIR-xx`), configuração inicial de persistência/migrações (se aplicável).
* **Fora de Escopo nesta Etapa:** telas de negócio, regras `RN-xx` finais e polimento visual.
* **Entregáveis Técnicos:**
  * Pasta `./<nome-do-repositorio>/` com estrutura de diretórios, `.gitignore`, `README.md` técnico e arquivos de configuração conforme `TRD.md`;
  * Repositório Git inicializado isoladamente em `./<nome-do-repositorio>/` (se aplicável), sem rastrear `Docs/` nem `.agents/`;
  * `.env.example` documentado em `./<nome-do-repositorio>/` (sem segredos reais);
  * Comandos padrão de execução, build, lint e testes funcionando localmente a partir de `./<nome-do-repositorio>/`.
* **Testes Preliminares Automatizados (`TP-00.x`):**

| ID | Tipo | Origem | Cenário / Verificação | Entrada / Pré-condição | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TP-00.1 | Smoke | `TRD` | Build e inicialização da aplicação | Ambiente local configurado em `./<nome-do-repositorio>/` | Aplicação inicia sem erros e responde ao healthcheck/comando base | Pendente |
| TP-00.2 | Smoke | `TRD` | Execução do runner de testes | Suite inicial configurada | Runner executa teste de sanidade com sucesso (exit code 0) | Pendente |
| TP-00.3 | Smoke | `TRD` | Isolamento do repositório Git *(se usa Git)* | `git status` dentro de `./<nome-do-repositorio>/` | Repositório operacional sem rastrear `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md` ou `CLAUDE.md` | Pendente |

* **Roteiro de Validação Manual / Smoke Test do Usuário:**
  1. Entrar em `./<nome-do-repositorio>/` e executar o comando local documentado no `TRD.md` (ex.: instalar dependências e iniciar servidor/CLI).
  2. Acessar a rota/tela inicial ou comando base e confirmar resposta sem erro no console.
  3. Executar o comando de testes e (se usar Git) verificar `git status` confirmando isolamento da documentação SDD.
* **Critério de Aprovação da Etapa:** todos os `TP-00.x` passando + aprovação explícita do usuário.
* **Registro de Execução (preenchido na Fase 3.2):**
  * *Data / Iterações de Ajuste / Arquivos e Evidências dos Testes:* [a preencher]
  * *Aprovado por:* [a preencher]
  * *Observações / Itens enviados para `LAP-xx`, `MEL-xx` (QA) ou `ERR-xx`:* [a preencher]

---

### ETP-01: [Nome Descritivo da Fatia Funcional]
* **Objetivo (Mínimo Funcional):** [Descrever em 1-2 frases o que o usuário conseguirá fazer de ponta a ponta ao final desta etapa.]
* **Dependências:** `ETP-00` aprovada.
* **Escopo Coberto:** `RF-xx`, `RN-xx`, `FLX-xx`, `TEL-xx` (estados essenciais), `CA-xx.x`, `COMP-xx`, `ENT-xx`, `INT-xx`, `DIR-xx`, `SEC-xx`.
* **Fora de Escopo / Deixado para Lapidação:** [O que não será polido agora para proteger o mínimo funcional.]
* **Entregáveis Técnicos:**
  * [Entidades/migrações/persistência da etapa];
  * [Serviços/regras de negócio `RN-xx` e endpoints/interfaces `INT-xx`];
  * [Telas/componentes mínimos `TEL-xx` integrados ao fluxo];
  * *(Se Modo B sem runner prévio na Fase 3.1)*: criar os arquivos/stubs de teste `TP-01.x` **antes** do código de produção (*Red → Green*).
* **Testes Preliminares Automatizados (`TP-01.x`):**

| ID | Tipo (Unitário / Integração / E2E) | Origem (`RN` / `CA` / `TEL` / `INT`) | Cenário (Sucesso / Erro) | Entrada / Pré-condição | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TP-01.1 | Unitário | `RN-01` | [Regra principal — caminho feliz] | ... | ... | Pendente |
| TP-01.2 | Unitário | `RN-01` | [Exceção / entrada inválida] | ... | ... | Pendente |
| TP-01.3 | Integração / E2E | `CA-01.1` | [Cenário BDD de sucesso] | ... | ... | Pendente |
| TP-01.4 | Integração / E2E | `CA-01.2` | [Cenário BDD de erro] | ... | ... | Pendente |

* **Roteiro de Validação Manual / Smoke Test do Usuário:**
  1. [Passo 1 — ação no fluxo feliz e verificação esperada.]
  2. [Passo 2 — simulação de erro/validação e verificação da mensagem/estado esperado.]
  3. [Passo 3 — verificação de persistência ou efeito colateral esperado.]
* **Critério de Aprovação da Etapa:** todos os `TP-01.x` passando (sem regressão nas etapas anteriores) + roteiro manual validado + aprovação explícita do usuário.
* **Registro de Execução (preenchido na Fase 3.2):**
  * *Data / Iterações de Ajuste / Arquivos e Evidências dos Testes:* [a preencher]
  * *Aprovado por:* [a preencher]
  * *Observações / Itens enviados para `LAP-xx`, `MEL-xx` (QA) ou `ERR-xx`:* [a preencher]

---

## 4. Preparação de Ambiente, Dados de Teste e Mocks [Obrigatória se houver persistência ou integrações]
* **Massa de Dados / Seed Inicial:** [Usuários de teste por `PER-xx`, registros fictícios e comando para popular/resetar ambiente de teste.]
* **Estratégia para Integrações Externas:** [Quais `INT-xx` usam mock/stub controlado inicialmente vs. ambiente sandbox real, e em qual etapa ocorre a integração real.]

---

## 5. Governança da Fase 3.2 (Iterações do MVP, Melhorias, Git e Contexto) [Obrigatória — concisa no Enxuto / detalhada no Completo]
* **Ciclo Iterativo Focado no MVP:** cada etapa segue o ciclo `Em Execução` → `Aguardando Validação` → (`Em Ajuste`, se houver falha no mínimo funcional, quantas vezes forem necessárias) → `Aprovada`. O objetivo da iteração de produzir e testar é concluir o **MVP funcional**.
* **Gate Obrigatório entre Etapas:** nunca iniciar a etapa seguinte sem: (1) testes preliminares + regressão passando; (2) validação manual e "De acordo" explícito do usuário; (3) atualização deste documento e de `Docs/STATUS.md`.
* **Gestão de Contexto:** ao aprovar cada etapa, recomenda-se executar `/encerrar` e iniciar a próxima etapa em um chat novo e limpo com `/executar-etapa` (usando `/retomar` apenas se precisar continuar a mesma etapa em outro chat; consulte o chat fixo `/init-projeto` para acompanhar o progresso geral).
* **Estratégia de Versionamento (Git):** repositório isolado em `./<nome-do-repositorio>/` (ignorando `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md` — ou estratégia não-destrutiva do TRD se convertido); disciplina: [Commit por etapa aprovada | Branch por etapa | Não utiliza Git]; **Git sempre transparente sob consulta prévia** (informar branch, merge, arquivos alterados, ausência de segredos, mensagem completa e comandos exatos antes de commitar).
* **Triagem de Solicitações de Melhoria e Desvios durante a Implantação:**
  * *Bug / falha no mínimo funcional da etapa:* corrige imediatamente (`Em Ajuste`) antes da aprovação.
  * *Lapidação pequena não-bloqueante (`LAP-xx`):* registra na Seção 8 para iteração de lapidação / Fase 3.3 sem atrasar o MVP.
  * *Ajuste grande / melhoria para versões futuras (`MEL-xx`):* registra na Seção 8 e Seção 10 — **passará pelo QA primeiramente** (avaliação de qualidade, impacto, critérios de aceite e sincronização com `BRD`/`PRD`/`TRD`) antes de entrar em planejamento/desenvolvimento futuro.
  * *Mudança excepcional de regra/arquitetura do MVP:* exige avaliação de impacto e atualização sincronizada de `BRD`/`PRD`/`TRD` com aval explícito do usuário antes de alterar o plano.

---

## 6. Matriz de Cobertura do MVP [Completo]
*(Garante que 100% do escopo `MVP (Essencial)` está alocado em etapas.)*

| Origem (`RF` / `RN` / `TEL` / `CA` / `RT`) | Etapa Alocada | Testes Preliminares (`TP-xx.x`) |
| :--- | :--- | :--- |
| RF-01 / RN-01 / TEL-01 / CA-01.1 | ETP-01 | TP-01.1, TP-01.2, TP-01.3 |

---

## 7. Riscos de Implantação e Mitigações [Completo]
| ID | Risco Técnico / Operacional | Etapa(s) Afetada(s) | Probabilidade / Impacto | Plano de Mitigação / Contingência |
| :--- | :--- | :--- | :--- | :--- |
| RSK-01 | ... | ETP-xx | Média / Alta | ... |

---

## 8. Registro Vivo de Lapidações e Solicitações de Melhoria (`LAP-xx` / `MEL-xx`) [Obrigatória]
*(Tabela viva para registrar: (a) **`LAP-xx`** — lapidações pequenas não-bloqueantes descobertas durante os testes do MVP; e (b) **`MEL-xx`** — ajustes grandes e solicitações de melhoria para versões futuras, que **devem passar pelo QA primeiramente** antes de entrar em desenvolvimento.)*

| ID | Etapa de Origem | Descrição da Lapidação / Melhoria | Tipo (`LAP` Pequena / `MEL` Grande) | Portão de QA / Impacto em Docs | Destino (Iteração Lapidação / Fase 3.3 / Versão Futura após QA) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| LAP-01 | *(A preencher durante a Fase 3.2)* | — | — | Não aplicável / Passar pelo QA primeiro | — | — |

---

## 9. Marco de Encerramento do MVP e Passagem para a Fase 3.3 [Obrigatória]
O MVP funcional será considerado concluído — liberando a execução da **Fase 3.3 (`auditoria-qa`)** — quando todos os critérios abaixo forem atendidos:
- [ ] Todas as etapas `ETP-00` a `ETP-NN` estão com status `Aprovada`.
- [ ] Todos os testes preliminares (`TP-xx.x`) de todas as etapas executam em conjunto (suite completa de regressão) com 100% de sucesso.
- [ ] Todos os fluxos ponta a ponta do `MVP (Essencial)` foram validados pelo usuário em ambiente de execução real.
- [ ] A Seção 8 foi revisada com o usuário: itens `LAP-xx` classificados para lapidação/Fase 3.3 e itens `MEL-xx` grandes confirmados na fila de **QA para versões futuras**.
- [ ] A Seção 13 (`CHANGELOG` e Registro de Erros `ERR-xx`) está atualizada e eventuais erros pendentes de ajuste futuro foram encaminhados (Fase 3.3 ou fila de QA).

---

## 10. Backlog Pós-MVP e Melhorias para Versões Futuras (Passam pelo QA Primeiramente) [Obrigatória se houver itens Pós-MVP no PRD/BRD ou `MEL-xx`]
*(Itens explicitamente preservados fora das etapas do MVP atual. Todos os itens grandes ou evoluções desta lista **passarão pelo QA primeiramente** — revisão de requisitos, critérios de aceite, impacto em BRD/PRD/TRD e plano de testes — antes de originar novas etapas de implantação.)*

| Origem (`RF` / `OBJ` / `RNF` / `MEL`) | Item / Melhoria Futura | Portão Obrigatório | Observação para Versões Futuras |
| :--- | :--- | :--- | :--- |
| RF-xx | ... | Passar pelo QA primeiro | ... |

---

## 11. Pendências de Planejamento em Aberto (`PEN-xx`) [Obrigatória se houver itens]
| ID | Pendência `[A validar]` | Criticidade (Bloqueante / Não Bloqueante) | Responsável | Etapa Impactada |
| :--- | :--- | :--- | :--- | :--- |
| PEN-01 | ... | Bloqueante | ... | ETP-xx |

---

## 12. Aprovação e Encaminhamento [Obrigatória]
* **Aprovado por:** [Usuário] em YYYY-MM-DD
* **Sincronização com BRD/PRD/TRD:** Sem alterações necessárias | `Docs/TRD.md` (e/ou `PRD.md`/`BRD.md`) atualizado em YYYY-MM-DD
* **Fechamento de Conversão (`Docs/CONTEXTO_CONVERSAO.md`):** Não aplicável (Projeto Novo) | Todas as `CONV-xx` de `/plano-implantacao` resolvidas e módulos `Baseline` validados em YYYY-MM-DD
* **Ação de Stubs de Teste (Modo B):** Não aplicável (Modo A) | Stubs gerados após aprovação em `./<nome-do-repositorio>/[caminho]` | Repositório sem runner — stubs serão gerados no início de cada etapa após `ETP-00` (*Red → Green*)
* **Próxima etapa:** Abrir chat novo e limpo acionando `/executar-etapa` para a primeira etapa pendente (`ETP-00` ou `ETP-01` — Fase 3.2)

---

## 13. CHANGELOG da Implantação e Registro de Erros/Incidentes (`ERR-xx`) [Obrigatória — preenchida na Fase 3.2]
*(Seção viva mantida continuamente pela skill `executar-etapa` para rastrear entregas, iterações de ajuste e incidentes técnicos úteis para manutenção, Fase 3.3 e ajustes futuros.)*

### 13.1. CHANGELOG da Implantação
| Data | Etapa / Iteração | Tipo (`Fundação` / `Entrega` / `Ajuste` / `Sincronização`) | Resumo das Alterações (Arquivos / Entregas) | Commit / Branch | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| YYYY-MM-DD | *(A preencher durante a Fase 3.2)* | — | — | — | — |

### 13.2. Registro de Erros e Incidentes durante a Implantação (`ERR-xx`)
| ID | Etapa / Data | Descrição do Erro / Sintoma | Causa Raiz | Ação / Correção Aplicada | Impacto / Ajuste Futuro (`Nenhum` / `Fase 3.3` / `QA` / `Próxima Etapa`) | Status (`Resolvido` / `Monitorar` / `Pendente Ajuste Futuro` / `Enviado para Fase 3.3` / `Enviado para QA`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| ERR-01 | *(A preencher durante a Fase 3.2)* | — | — | — | — | — |
```

---

## 5. Critérios de Qualidade e Portão de Aprovação

Antes de marcar `Docs/PLANO_IMPLANTACAO.md` como **Aprovado** e atualizar `Docs/STATUS.md` (incluindo eventuais pendências não bloqueantes qualificadas como `PLANO/PEN-xx` e o comando pronto para abrir chat novo com `/executar-etapa`), o agente deve validar rigorosamente este checklist:

- [ ] O plano resultou de leitura prévia abrangente + inspeção de `./<nome-do-repositorio>/` + entrevista ativa com orientação de Tech Lead, nunca de geração unilateral sem perguntas.
- [ ] `Docs/BRD.md`, `Docs/PRD.md` (quando não dispensado formalmente) e `Docs/TRD.md` estão todos com status `Aprovado` e 100% sincronizados com o plano.
- [ ] Pasta dedicada `./<nome-do-repositorio>/`, isolamento do Git (ignorando `Docs/` e `.agents/`) e regra de Git transparente sob consulta prévia estão formalizados no cabeçalho, na `ETP-00` e na Seção 5.
- [ ] 100% do escopo `MVP (Essencial)` *(e `Baseline`/`Ajuste`/`Novo` se convertido, sem reescrever `Baseline` já pronto)* (`RF-xx`, `RN-xx`, `TEL-xx`, `FLX-xx`, `CA-xx.x`, `COMP-xx`, `ENT-xx`, `INT-xx`) está contemplado nas etapas `ETP-00`..`ETP-NN`, sem antecipar código para itens `Pós-MVP (v2+)`.
- [ ] Cada etapa entrega um **mínimo funcional** coeso, respeita dependências técnicas e tem escopo dimensionado para 1 sessão de `/executar-etapa`.
- [ ] A abordagem de testes preliminares (**Modo A** ou **Modo B**) foi escolhida explicitamente pelo usuário após orientação técnica sobre o estado de `./<nome-do-repositorio>/`.
- [ ] Todas as etapas possuem **testes preliminares automatizados (`TP-xx.x`)** rastreados (sucesso e erro) + **roteiro objetivo de validação manual** + critério claro de aprovação.
- [ ] Todos os IDs (`ETP-xx`, `TP-xx.x`, `LAP-xx`, `MEL-xx`, `RSK-xx`, `PEN-xx`, `ERR-xx`) são únicos e consistentes, e nenhum segredo real está escrito no documento.
- [ ] A natureza iterativa focada no MVP (incluindo o status `Em Ajuste` e `Baseline (Já Implementado)` quando aplicável), a tabela viva de progresso (Seção 2), o registro vivo de `LAP-xx` / `MEL-xx` (Seção 8 — com encaminhamento obrigatório de ajustes grandes/melhorias futuras para o QA primeiramente), os critérios de passagem para a Fase 3.3 (Seção 9) e a seção viva de `CHANGELOG` e Erros `ERR-xx` (Seção 13) estão presentes e claros.
- [ ] *(Se convertido)* Todas as `CONV-xx` de `/plano-implantacao` foram resolvidas (convertidas em etapas/testes/riscos, descartadas com o usuário ou promovidas a `PEN-xx`), sem assumir automaticamente docs `Desatualizada` (Seção 2) ou módulos ignorados (salvo uso confirmado pelo usuário após alerta).
- [ ] **Portão de bloqueio:** existem **zero** pendências `PEN-xx` marcadas como `Bloqueante` em aberto na Seção 11.
- [ ] O usuário revisou `Docs/PLANO_IMPLANTACAO.md` e aprovou explicitamente seu conteúdo (e, caso Modo B com `./<nome-do-repositorio>/` já configurado, autorizou a geração dos stubs de teste preliminares).
