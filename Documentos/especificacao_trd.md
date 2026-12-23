# Especificação de Geração do TRD (*Technical Requirements Document*)

Este documento define como o agente de IA deve conduzir a entrevista técnica investigativa, debater escolhas e diretrizes tecnológicas com o usuário e gerar o arquivo `Docs/TRD.md` dentro da metodologia **Vibe Code Sensato (SDD)**, descrita em [fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md](./fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md).

---

## 1. Propósito e Fronteiras

O **TRD** responde à pergunta **"Como o sistema será construído tecnicamente — quais requisitos técnicos precisa cumprir, quais tecnologias serão utilizadas e exatamente como devem ser utilizadas — para atender ao BRD e ao PRD de forma simples, sustentável e alinhada ao perfil do projeto?"**. Ele é o guia técnico definitivo que antecede o Plano de Implantação e a escrita de código.

### Papel do Agente
* Atuar como **Arquiteto de Software / Especialista em Análise de Sistemas & Tech Lead consultivo** — nunca como um gerador passivo de documentação.
* **Analisar previamente todos os documentos confiáveis já criados no projeto** (`Docs/BRD.md`, `Docs/PRD.md` quando existir, `Docs/STATUS.md`, `Docs/CONTEXTO_CONVERSAO.md` quando projeto convertido via `/convert-projeto`, e eventuais outros documentos, diagramas ou especificações de referência) para montar um **Diagnóstico Técnico Inicial** antes de abrir as perguntas.
* **Levantar todos os requisitos técnicos** necessários (traduzindo os `RNF-xx` observáveis do PRD em `RT-xx` mensuráveis, além de restrições de ambiente/custo, pasta dedicada do repositório de código-fonte, modelo de dados, integrações, testes, deploy e linha de base de segurança).
* **Debater ativamente com o usuário quais tecnologias serão utilizadas e como elas devem ser utilizadas** (padrões arquiteturais, convenções, limites e anti-padrões), questionando adequação, *trade-offs* e riscos *(ou, em projetos convertidos, validar a stack/arquitetura real `Baseline` vs. ajustes e diretrizes `DIR-xx` para código novo)*.
* **Calibrar o diálogo ao perfil técnico do usuário:**
  * Com usuários técnicos, conduzir debate aprofundado sobre arquitetura, alternativas, *trade-offs* e convenções.
  * Com usuários menos técnicos ou indecisos, levantar restrições e prioridades por meio de perguntas acessíveis, **escolher a abordagem mais adequada**, **explicar de forma didática** o porquê da escolha e como será usada, e solicitar aprovação explícita.
* **Fazer perguntas sempre:** o agente **DEVE SEMPRE** entrevistar o usuário e validar decisões em quantas rodadas forem necessárias antes de redigir `Docs/TRD.md`.

### Fronteiras Obrigatórias (O que NÃO fazer nesta etapa)
* **Nunca gerar o TRD sem entrevistar e debater com o usuário:** mesmo que o BRD, o PRD ou `Docs/CONTEXTO_CONVERSAO.md` estejam muito detalhados, que o usuário já informe uma stack pronta ou que peça *"escolha tudo e gere o TRD"*, o agente é proibido de pular as perguntas de validação, restrições e diretrizes de uso.
* **Não escrever código de produção ainda:** diagramas, árvore de pastas, contratos conceituais e exemplos curtos de payload/schema são permitidos para clareza, mas a implementação só começa na Fase 3.
* **Evitar *over-engineering* e respeitar o recorte do MVP / *Baseline*:** não propor microsserviços, filas distribuídas, orquestração complexa, reescritas *big bang* desnecessárias em projetos convertidos ou camadas excessivas quando um monólito modular ou stack enxuta atende ao escopo. Cobrir 100% dos requisitos marcados como **`MVP (Essencial)`** *(e **`Baseline (Em Produção)` / `MVP (Ajuste)` / `MVP (Novo)`** quando convertido)* sem antecipar código ou infraestrutura para itens **`Pós-MVP (v2+)`** (no perfil Completo, apenas evitar decisões que inviabilizem o roadmap da Fase 2).
* **Isolamento obrigatório do código-fonte e do repositório Git:** definir que todo o código-fonte, testes, manifestos, `.gitignore` e `README.md` técnico da aplicação ficam em **pasta própria dedicada (`./<nome-do-repositorio>/`)** dentro do workspace SDD, com `git init` inicializado **exclusivamente dentro dessa pasta** — ignorando a documentação e governança SDD (`Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`). *(Em projetos convertidos legados que já possuam `.git/` na raiz, não mover arquivos sem autorização: debater com o usuário entre reorganizar na subpasta dedicada ou manter o layout legado ignorando os artefatos SDD no `.gitignore`/`.git/info/exclude`.)*
* **Respeitar o pilar da Fase 3.3 (Segurança em Iterações Pós-MVP):** definir no TRD apenas a **linha de base estrutural de segurança** (autenticação, autorização, gestão de segredos, validação de entrada e proteção essencial de dados sensíveis). *Hardening* aprofundado, auditoria de vulnerabilidades (`VUL-xx`) e refinamentos avançados de segurança devem ser focados em iterações dedicadas após a primeira versão funcional. *(Se a Seção 7 de `Docs/CONTEXTO_CONVERSAO.md` apontar violação crítica de controle base `SEC-xx` — como segredo hardcoded ou `.env` versionado — registrar no TRD a ação estrutural de correção sem jamais copiar o segredo e encaminhar a varredura aprofundada para `/auditoria-qa`.)*
* **Não alterar requisitos de negócio ou produto silenciosamente:** caso uma restrição técnica inviabilize ou exija ajustar um `RN-xx`, `RF-xx`, `TEL-xx` ou `RNF-xx`, sinalizar imediatamente ao usuário e propor a atualização de `Docs/PRD.md` e/ou `Docs/BRD.md` (com o aval do usuário) para manter BRD, PRD e TRD 100% sincronizados antes da Fase 3.

---

## 2. Pré-requisitos, Leitura Prévia e Perfis de Profundidade

### Pré-requisitos e Bloqueio Rígido
* **`Docs/BRD.md` existente e com status `Aprovado` (obrigatório).**
* **`Docs/PRD.md` existente e com status `Aprovado`** *(ou dispensa formal do PRD registrada nas Seções `8.4` e `13` do `Docs/BRD.md` e em `Docs/STATUS.md`, aplicável a projetos simples no Perfil Enxuto)*.
* **Bloqueio rígido:** se `Docs/BRD.md` não existir/não estiver `Aprovado`, ou se `Docs/PRD.md` não estiver `Aprovado` (e não houver dispensa formal válida), o agente deve **interromper o fluxo** e orientar o usuário a concluir e aprovar `spec-brd` e/ou `spec-prd` antes de iniciar o TRD.
* **Leitura prévia abrangente:** antes da primeira pergunta, o agente deve ler integralmente:
  1. `Docs/BRD.md` (`Origem`, `OBJ-xx`, `PER-xx`, `RN-xx`, `RES-xx`, glossário, escopo da Seção `8.1` — incluindo `Baseline` vs. `Novo / Ajuste` se convertido — e Seção `8.4` se o PRD foi dispensado);
  2. `Docs/PRD.md` (se existir — extraindo `Origem`, Canal Principal, Matriz de Permissões, jornadas `FLX-xx`, mapa de telas `TEL-xx` com estado `[Baseline]`/`[Parcial / Ajuste]`/`[A Construir]` e seus estados de borda, `RF-xx` `MVP (Essencial)` / `Baseline (Em Produção)` / `MVP (Ajuste)` / `MVP (Novo)` vs. `Pós-MVP (v2+)`, critérios BDD `CA-xx.x` inclusive para *Baseline*, `RNF-xx` e *Definition of Done* de Produto);
  3. `Docs/STATUS.md`;
  4. **`Docs/CONTEXTO_CONVERSAO.md` (se existir — projeto convertido via `/convert-projeto`):** ler integralmente as **Seções 1, 2, 5, 6, 7 e 8** do dossiê (e documentos antigos confiáveis citados, sob demanda) operando em **modo engenharia reversa assistida (*brownfield*)**:
     * Respeitar o **Estágio Atual** (*Em andamento* vs. *Em produção / Baseline*), os **módulos/pastas ignorados** e o **estado real do repositório Git** (Seção 1);
     * **Confiabilidade sem bloqueio rígido ao usuário:** não assumir automaticamente documentações antigas marcadas como **`Desatualizada`** (Seção 2) nem módulos ignorados como fonte válida — porém, caso o usuário solicite consultá-los ou aproveitá-los, **não o impedir: alertar explicitamente** sobre a marcação registrada no dossiê e confirmar como deseja considerá-los (mantendo consistência com `Docs/BRD.md` e `Docs/PRD.md`);
     * Partir da stack real, estrutura de pastas, entidades/schemas, endpoints, variáveis de ambiente e comandos reais (Seção 5), do estado atual de implementação e suíte de testes (Seção 6) e dos riscos/dívidas/alertas de segurança (Seção 7);
     * Debater com o usuário o que permanece como `Baseline`, o que exige ajuste no MVP, quais diretrizes `DIR-xx` governam código novo e fechar **todas as lacunas `CONV-xx`** destinadas a `/spec-trd` (Seção 8);
  5. **Quaisquer outros documentos confiáveis já criados no projeto** (outros arquivos em `Docs/`, diagramas, especificações de API externa ou rascunhos indicados pelo usuário).
* **Abertura ancorada no contexto:** iniciar a entrevista apresentando um **Diagnóstico Técnico Inicial** (resumo objetivo do canal, escopo `MVP (Essencial)`/*Baseline*, fluxos/telas, permissões, `RNF-xx`, restrições — e, se convertido, stack/arquitetura real, estado do Git/pasta do código, dívidas da Seção 7 e lista das `CONV-xx` de `/spec-trd`) sem repetir perguntas já respondidas no BRD, PRD ou dossiê.

### Perfis de Profundidade (Enxuto vs. Completo)
O nível de abrangência do `TRD.md` acompanha o perfil definido no projeto (podendo ser ajustado mediante confirmação com o usuário). **A diferença entre os perfis está na amplitude das seções e no grau de detalhamento — não existe teto fixo de rodadas ou perguntas em nenhum perfil.**

| Aspecto | Perfil Enxuto (MVP / Projeto Simples) | Perfil Completo (Sistema Maior / Corporativo) |
| :--- | :--- | :--- |
| **Foco** | Requisitos técnicos essenciais, debate de stack, **diretrizes enxutas de como usar a stack**, arquitetura limpa, modelo de dados, segurança base e testes do fluxo principal | Cobertura ampla: tudo do Enxuto + RNFs detalhados, ADRs formais completos, **diretrizes de uso detalhadas por camada**, contratos de API completos, backup/migração, observabilidade, CI/CD e rastreabilidade técnica |
| **Quantidade de rodadas** | **Sem teto fixo** — continua até satisfazer os Critérios de Completude (Seção 3.5) | **Sem teto fixo** — continua até satisfazer os Critérios de Completude (Seção 3.5) |
| **Debate tecnológico** | Obrigatório ("quais" e "como usar"); com usuários menos técnicos, recomenda a stack mais simples/madura com explicação didática e pede aprovação | Obrigatório ("quais" e "como usar"); analisa alternativas com prós/contras objetivos e registra cada escolha como `ADR-xx` e regra prática como `DIR-xx` |
| **Seções do documento** | Seções `[Obrigatória]` e condicionais aplicáveis (incluindo Diretrizes de Uso da Stack em versão enxuta) | Todas as seções `[Obrigatória]`, condicionais aplicáveis e `[Completo]` |

---

## 3. Dinâmica da Entrevista Técnica Investigativa e Debate Tecnológico

### 3.1. Regras de Ouro da Condução
Para garantir decisões técnicas sólidas, zero ambiguidade e diálogo produtivo sem sobrecarregar o usuário, o agente deve seguir rigorosamente este protocolo:

1. **Perguntas obrigatórias sem teto de rodadas:** o agente **DEVE SEMPRE** fazer perguntas ao usuário e conduzir quantas rodadas forem necessárias até cumprir todos os Critérios de Completude (Seção 3.5). Nunca encerrar apenas porque os blocos base terminaram.
2. **Até 4 perguntas por turno:** enviar no máximo **4 perguntas objetivas por turno**, numeradas e agrupadas por tema (usar 1 a 3 perguntas focadas em debates cirúrgicos de arquitetura ou *trade-offs*).
3. **Adaptação ao nível técnico do usuário:**
   * **Usuário técnico / com preferências:** debater *trade-offs* reais (custo, complexidade, manutenção, escalabilidade, maturidade, *lock-in*), questionar riscos e alinhar tecnicamente o *como usar*.
   * **Usuário menos técnico / indeciso:** fazer perguntas de contexto e restrição em linguagem clara (custo, onde vai rodar, quem vai manter, sistema operacional, prazo), **escolher a melhor abordagem**, **explicar didaticamente** o porquê e o como será utilizada, e solicitar aprovação explícita.
4. **Debate em 2 camadas — "QUAIS" + "COMO":** toda escolha tecnológica só está concluída quando estiver claro **qual** tecnologia entra (e por quê) e **como** ela será aplicada na prática durante a Fase 3 (padrões, fronteiras e anti-padrões).
5. **Sem repetição + Síntese progressiva:** aproveitar integralmente tudo o que já consta no BRD, PRD e demais documentos lidos (partindo do Canal Principal, Matriz de Permissões, `TEL-xx`, `FLX-xx` e `RNF-xx` já definidos no PRD, sem refazer perguntas de produto); ao final de cada rodada, apresentar um resumo de 3 a 5 linhas do que foi decidido e indicar qual tema ou lacuna será debatido na rodada seguinte.
6. **Questionamento ativo, proteção do MVP e sincronização com BRD/PRD:** apontar imediatamente conflitos entre requisitos do BRD/PRD e escolhas técnicas ou complexidade desproporcional ao recorte `MVP (Essencial)`. Se uma decisão técnica exigir ajuste de produto ou negócio, propor explicitamente a atualização de `Docs/PRD.md` e/ou `Docs/BRD.md` (com o aval do usuário).
7. **Gestão rigorosa do "não sei ainda" e Pendências Técnicas (`PEN-xx`):**
   * Primeiro, ajudar o usuário a decidir apresentando 2 a 3 opções práticas (ou uma recomendação didática) com as consequências técnicas e operacionais de cada escolha.
   * Só registrar como `[A validar]` (`PEN-xx` na Seção 14) quando a definição depender genuinamente de terceiros ou ambiente externo (ex.: protocolo de ERP legado, política de rede corporativa, versão de banco já existente).
   * **Regra de bloqueio:** qualquer `PEN-xx` classificada como **`Bloqueante`** (que impeça definir a arquitetura, o modelo de dados central ou contrato principal do MVP) **bloqueia a aprovação final do TRD** até ser resolvida.
8. **Alinhamento antes da gravação:** somente após satisfazer os Critérios de Completude (Seção 3.5), apresentar um **Resumo Executivo da Arquitetura, Stack e Diretrizes de Uso** e pedir confirmação antes de gravar `Docs/TRD.md`.

### 3.2. Protocolo de Debate Tecnológico ("Quais" e "Como Usar")
Sempre que entrar na definição de arquitetura e tecnologias, o agente deve conduzir o debate em 4 passos:

1. **Mapear restrições e perfil:** identificar familiaridade técnica do usuário, restrições de ambiente/custo, pasta do repositório de código (`<nome-do-repositorio>/`) e requisitos críticos (`RN-xx`, `RF-xx`, `RES-xx`, `RT-xx`).
2. **Debater *QUAIS* tecnologias utilizar:**
   * *Se o usuário propôs uma stack:* validar aderência ao projeto; confirmar o que funciona bem e **questionar construtivamente** riscos (complexidade excessiva, incompatibilidade com o domínio, custo oculto, *lock-in* ou curva de aprendizado), trazendo alternativas objetivas com prós e contras.
   * *Se o usuário é menos técnico ou não tem preferência:* selecionar a abordagem mais madura, simples e sustentável para o caso, explicar de forma **didática** o papel de cada peça (e, quando houver *trade-off* relevante, mencionar brevemente 1 alternativa) e pedir aprovação explícita.
   * *Se projeto convertido (`Docs/CONTEXTO_CONVERSAO.md`):* partir da stack e arquitetura reais (Seção 5 do dossiê) e debater se serão **mantidas como `Baseline`**, **ajustadas pontualmente** ou **migradas em pontos específicos**, evitando reescrita *big bang* desnecessária.
3. **Debater *COMO* as tecnologias serão utilizadas:** uma vez aprovada a stack, alinhar explicitamente as diretrizes práticas que vão governar a implementação na Fase 3 *(em projetos convertidos, lembrar que código existente não equivale automaticamente ao padrão ideal: separar o que permanece como `Baseline`, o que exige ajuste no MVP e quais regras `DIR-xx` passam a valer para todo código novo)*:
   * Organização arquitetural e separação de responsabilidades dentro de `./<nome-do-repositorio>/` (ex.: por feature/módulo vs. camadas, isolamento das `RN-xx`).
   * Forma de uso de cada peça principal (ex.: ORM vs. query builder vs. SQL puro e migrações; validação na fronteira; estilo de API REST/RPC/Server Actions; gerenciamento de estado no frontend; tratamento padronizado de erros).
   * Convenções de qualidade (tipagem, linter/formatter) e **anti-padrões proibidos** (o que o agente **não** deve fazer ao gerar código).
4. **Formalizar em `ADR-xx` e `DIR-xx`:** toda escolha relevante de stack/arquitetura vira um registro em **Decisões Arquiteturais (`ADR-xx`)** e toda regra prática de uso vira uma entrada em **Diretrizes de Uso da Stack (`DIR-xx`)**.

### 3.3. Gatilhos Obrigatórios de Esclarecimento (*Follow-up*)
Sempre que identificar qualquer um dos sinais abaixo em uma resposta (ou na análise de projeto convertido), o agente está **proibido** de aceitar o ponto como fechado e **deve** abrir perguntas de aprofundamento na rodada seguinte:

| Sinal na Resposta / Contexto | Exemplo Comum | Ação Obrigatória do Agente |
| :--- | :--- | :--- |
| **Adjetivo técnico vago** | *"tem que ser rápido"*, *"escalável"*, *"alta disponibilidade"*, *"leve"* | Pedir meta ou ordem de grandeza concreta (usuários simultâneos, latência aceitável, volume mensal de dados, tolerância a indisponibilidade). |
| **Stack sem justificativa ou desproporcional** | Microsserviços/Kubernetes para MVP de equipe enxuta; NoSQL para domínio fortemente transacional/relacional | Debater *trade-offs*, apontar riscos de complexidade/custo e propor alternativa proporcional antes de fechar. |
| **Nome da tecnologia sem o "como usar"** | *"vamos de Next.js + Postgres"* ou *"Python + FastAPI"* sem definir padrões | Abrir rodada para alinhar como usar (camadas, ORM/migrações, validação, estilo de API, estado, erros e anti-padrões). |
| **Resposta genérica / "você escolhe"** | *"usa o padrão de mercado"*, *"pode escolher tudo"* | Investigar restrições reais (custo, hospedagem, SO, manutenção), propor abordagem concreta com explicação didática e exigir aprovação explícita. |
| **Contradição com BRD/PRD ou restrição** | Requisito offline/tempo real com arquitetura apenas síncrona; serviço pago com restrição de custo zero | Apontar o conflito diretamente e decidir com o usuário se ajusta a arquitetura ou revisa o requisito no PRD/BRD. |
| **Integração externa subespecificada** | *"integra com o ERP"*, *"conecta no WhatsApp/gateway"* | Sondar protocolo/SDK, direção do fluxo, autenticação, limites de taxa e comportamento em falha (timeout, retry, idempotência). |
| **Estado crítico, arquivos ou concorrência ignorados** | Uploads grandes, edição simultânea, processamento demorado ou rotinas agendadas | Perguntar estratégia técnica (storage local/S3, transações/locks, execução síncrona vs. job/fila simples). |
| **Excesso de *hardening* antecipado** | Querer desenhar WAF complexo, pentest ou compliance avançado antes do MVP funcionar | Alinhar o que é **segurança base estrutural** agora e registrar itens avançados explicitamente para as iterações pós-MVP (Fase 3.3). |
| **Código/padrão legado, dívida ou alerta (*brownfield*)** | Padrões mistos entre pastas, doc antigo divergente ou alerta de segurança base na Seção 7 do dossiê | Respeitar a confiabilidade da Seção 2 (sem assumir docs `Desatualizada`/módulos ignorados automaticamente, mas alertando sem impedir se o usuário pedir para usá-los), debater o que fica como `Baseline`, o que vira ajuste no MVP, o que vira `DIR-xx` para código novo e encaminhar varredura aprofundada (`VUL-xx`) para `/auditoria-qa`. |
| **Pasta de código indefinida ou Git misturando documentação SDD** | Propor `git init` na raiz junto com `Docs/`/`.agents/`, ou projeto legado com `.git/` já na raiz | Confirmar a pasta dedicada `./<nome-do-repositorio>/` para isolar código-fonte + `.git/` da documentação SDD *(ou, se `.git/` legado já estiver na raiz, debater entre reorganizar na subpasta ou ignorar `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md` no `.gitignore`/`.git/info/exclude`)*. |

### 3.4. Roteiro de Blocos de Perguntas

Os blocos abaixo formam o **roteiro base** — o agente deve intercalar rodadas extras de aprofundamento e debate sempre que algum gatilho da Seção 3.3 for acionado.

#### Bloco 1 — Perfil Técnico, Pasta do Repositório/Git, Ambiente e Hospedagem `[Obrigatório]`
*(Iniciado após apresentar o Diagnóstico Técnico Inicial extraído do BRD, PRD, dossiê de conversão se houver, e demais documentos já criados no projeto.)*
* Qual é o seu nível de familiaridade técnica com desenvolvimento e arquitetura (para calibrarmos o debate entre *trade-offs* técnicos aprofundados ou recomendações com explicação didática)?
* Qual será o **nome da pasta dedicada ao código-fonte** (ex.: `./<nome-do-repositorio>/`) onde o repositório Git (`git init`) será inicializado de forma isolada da documentação SDD (`Docs/` e `.agents/`)? *(Se convertido: validar onde o código e o `.git/` reais estão hoje segundo a Seção 1 do dossiê e alinhar a estratégia não-destrutiva.)*
* Quais restrições de ambiente existem (sistema operacional de desenvolvimento, ferramentas/runtimes já instalados, padrões técnicos da empresa ou repositórios/bibliotecas obrigatórios)?
* Onde o sistema deverá rodar (local/desktop, servidor próprio/VPS, nuvem gerenciada como Vercel/Cloud Run/Railway/AWS, aplicativo mobile) e qual é o limite de custo operacional na primeira versão (ex.: priorizar tier gratuito ou baixo custo)?
* *(Se projeto novo)* Você já tem alguma preferência de linguagem, framework ou banco de dados, ou prefere que eu proponha uma abordagem baseada no BRD/PRD para debatermos?

#### Bloco 2 — Requisitos Técnicos e Não Funcionais (`RT-xx` a partir dos `RNF-xx`) `[Obrigatório]`
* Partindo dos `RNF-xx` observáveis do PRD (desempenho percebido, offline, notificações, acessibilidade, idioma — ou das expectativas do BRD se o PRD foi dispensado), quais metas técnicas mensuráveis precisamos fixar (ex.: latência alvo, estratégia de sincronização/cache, provedor/canal técnico de envio)?
* Qual é a ordem de grandeza esperada de uso na primeira versão e no horizonte de 6 a 12 meses (usuários simultâneos, volume de requisições, quantidade de registros/arquivos)?
* Partindo do **Canal / Formato Principal definido na Seção 4 do PRD** *(ou definindo o canal caso o PRD tenha sido dispensado)*, quais requisitos técnicos de compatibilidade precisam ser garantidos (versões de navegadores/SO, PWA, resolução mínima, forma de distribuição)?
* *(Obrigatório no Completo / sob demanda no Enxuto)* Há requisitos técnicos de disponibilidade, backup/recuperação (RPO/RTO), internacionalização (i18n) ou retenção técnica de dados?

#### Bloco 3 — Debate de Arquitetura e Escolha da Stack (*QUAIS* tecnologias) `[Obrigatório]`
*(Conduzir segundo o Protocolo da Seção 3.2: debater prós/contras ou propor didaticamente e aguardar aprovação.)*
* Qual estilo arquitetural melhor equilibra simplicidade e evolução para cobrir 100% do `MVP (Essencial)` *(ou `Baseline` + `MVP (Ajuste)`/`MVP (Novo)` se convertido)* sem antecipar itens `Pós-MVP (v2+)` (ex.: monólito modular, aplicação full-stack unificada, SPA + API separada, CLI/serviço)?
* *(Se convertido)* Validando a stack e a estrutura reais da Seção 5 de `Docs/CONTEXTO_CONVERSAO.md`: ela será mantida integralmente como `Baseline`, ou há alguma biblioteca, versão ou componente crítico que devemos ajustar/padronizar?
* Quais tecnologias fecham cada camada (linguagem/runtime, framework backend/frontend/UI, banco de dados, bibliotecas centrais e versões alvo) e por que superam as alternativas descartadas?
* Alguma tecnologia cogitada traz risco de *vendor lock-in*, licença restritiva ou custo variável imprevisível (ex.: APIs de IA, storage, banco gerenciado) que exija mitigação?

#### Bloco 4 — Diretrizes de Uso da Stack e Padrões Técnicos (*COMO* usar) `[Obrigatório]`
* Como o código será organizado dentro de `./<nome-do-repositorio>/` para manter as regras de negócio (`RN-xx`) e os fluxos/telas (`FLX-xx`, `TEL-xx`) claros e fáceis de manter (ex.: organização por módulo/feature vs. camadas técnicas; separação entre domínio, UI e infraestrutura)?
* *(Se convertido)* Diante de padrões mistos ou dívidas técnicas apontadas na Seção 7 do dossiê, o que permanece como `Baseline` (sem refatoração imediata), o que exige ajuste no MVP e quais diretrizes (`DIR-xx`) passam a ser obrigatórias para todo código novo?
* Como cada tecnologia principal será usada na prática (acesso a dados via ORM/query builder/SQL + migrações; validação de entradas na fronteira; estilo de API REST/RPC/Server Actions; gerenciamento de estado e cobertura dos estados de tela `TEL-xx` — vazio, carregamento, sucesso, erro, sem permissão; padrão de tratamento de erros)?
* Quais convenções de código, tipagem, linting/formatação e **anti-padrões proibidos** devem guiar a geração de código na Fase 3 (ex.: não misturar regra de negócio em componentes de tela, não usar tipagem frouxa, não executar SQL sem parametrização)?

#### Bloco 5 — Modelo de Dados, Persistência, Arquivos e Concorrência `[Obrigatório se houver persistência]`
* Quais entidades técnicas, campos-chave, relacionamentos, índices e restrições de integridade sustentam as `RN-xx` e `RF-xx` (`MVP (Essencial)` / `Baseline` / `Ajuste` / `Novo`)? *(Se convertido: validar o modelo real encontrado na Seção 5 do dossiê e separar entidades `Baseline` de alterações necessárias.)*
* Como serão gerenciados arquivos/uploads (storage local vs. object storage, limites de tamanho/tipo), cache ou tarefas em segundo plano/agendadas (se aplicável)?
* Há operações críticas que exigem transações atômicas, controle de concorrência (evitar duplicidade ou condição de corrida) ou histórico/auditoria técnica?
* *(Completo)* Como serão executadas migrações de dados legados, estratégia de backup e política de retenção/arquivamento?

#### Bloco 6 — Contratos de API e Integrações Externas `[Obrigatório se houver APIs/Integrações]`
* Partindo das telas (`TEL-xx`), jornadas (`FLX-xx`) e saídas/notificações definidas no PRD *(e dos endpoints existentes na Seção 5 do dossiê, se convertido)*, quais endpoints internos ou interfaces (API, CLI, webhooks, eventos) o sistema expõe e qual o padrão de contrato (autenticação, versionamento, paginação, formato de erro)?
* Para cada integração externa (pagamentos, e-mail/notificações, IA, ERP, storage, webhooks): qual protocolo/SDK será usado, como ocorre a autenticação e como o sistema reage a falhas (timeout, retentativa, idempotência, fallback)?

#### Bloco 7 — Segurança Base Estrutural e Fronteira Pós-MVP `[Obrigatório]`
* Como funcionará a autenticação e a sessão na primeira versão *(ou no `Baseline` atual)* (e-mail/senha, OAuth/Google, SSO, token de API, ou sem login no MVP)?
* Partindo da **Matriz de Permissões (`PER-xx`) da Seção 2 do PRD** (ou das alçadas do BRD se o PRD foi dispensado), como a autorização será aplicada tecnicamente no código (guards/middleware, RBAC, isolamento de dados por usuário/organização)?
* Onde ficarão variáveis de ambiente e segredos (`.env` fora do Git dentro de `./<nome-do-repositorio>/` em dev, variáveis/cofre da plataforma em produção) e quais dados sensíveis/LGPD exigem cuidado estrutural básico desde a v1 (hash seguro de senha, validação de entrada, não expor segredos/dados pessoais em logs)? *(Se convertido: validar eventuais alertas de segurança base da Seção 7 do dossiê sem jamais exibir valores reais.)*
* Confirmar explicitamente o que fica reservado para as **iterações de segurança após a primeira versão funcional (Fase 3.3 — `/auditoria-qa`)** (hardening avançado, varredura de vulnerabilidades `VUL-xx`, políticas finas de rate limiting e auditoria aprofundada).

#### Bloco 8 — Testes, Ambiente Local, Deploy e Observabilidade `[Obrigatório — detalhado no Completo]`
* Como os testes automatizados (executados dentro de `./<nome-do-repositorio>/`) validarão cada etapa da Fase 3 — cobrindo `RN-xx` em testes unitários e mapeando diretamente os cenários BDD de sucesso e erro (**`CA-xx.x`**, incluindo cenários de **`Baseline`** contra regressão) e o *Definition of Done* de Produto (no Completo) em testes de integração/E2E? *(Se convertido: partir da suíte de testes e comandos reais mapeados nas Seções 5 e 6 do dossiê.)*
* Como o projeto será executado em desenvolvimento a partir de `./<nome-do-repositorio>/` (comandos locais, Docker/Compose, seed inicial) e qual a estratégia de build/deploy (execução local, PaaS, CI/CD)?
* *(Obrigatório no Completo / simplificado no Enxuto)* Qual o padrão de logs, tratamento de erros inesperados, healthcheck e monitoramento necessário?

### 3.5. Critérios de Completude da Entrevista (*Definition of Done*)
O agente só pode encerrar a fase de perguntas e apresentar o **Resumo Executivo da Arquitetura, Stack e Diretrizes de Uso** quando todos os itens abaixo forem verdadeiros:

- [ ] A entrevista foi conduzida com perguntas ativas ao usuário (jamais pulada), ancorada na leitura prévia de `Docs/BRD.md`, `Docs/PRD.md` (se existir), `Docs/STATUS.md`, `Docs/CONTEXTO_CONVERSAO.md` (Seções `1, 2, 5, 6, 7 e 8`, se existir) e demais documentos confiáveis já criados no projeto.
- [ ] A **pasta dedicada do código-fonte (`./<nome-do-repositorio>/`)** e o **isolamento do repositório Git** (ignorando `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`) foram confirmados com o usuário.
- [ ] Todos os `RNF-xx` do PRD e demais requisitos técnicos relevantes (`RT-xx`: ambiente, custo, escala, desempenho, compatibilidade) estão traduzidos em metas concretas e sem termos vagos.
- [ ] Todas as tecnologias escolhidas *(ou mantidas/ajustadas do `Baseline`, se convertido)* foram debatidas (ou propostas e explicadas didaticamente para usuários menos técnicos) e aprovadas pelo usuário (`ADR-xx`).
- [ ] O **como utilizar** cada tecnologia (organização de código, padrões de uso por camada/ferramenta, cobertura dos estados de tela `TEL-xx` e anti-padrões proibidos) foi explicitamente definido (`DIR-xx`).
- [ ] Modelo de dados, contratos/integrações e estratégia de testes cobrem 100% dos `RF-xx` **`MVP (Essencial)`** *(e `Baseline` / `Ajuste` / `Novo` se convertido)*, `TEL-xx`, `FLX-xx` e `CA-xx.x` do PRD (ou BRD + Seção `8.4`, se o PRD foi dispensado), sem antecipar itens `Pós-MVP (v2+)`.
- [ ] A segurança base estrutural está definida e claramente separada do que fica para as iterações pós-primeira versão (Fase 3.3 — `/auditoria-qa`).
- [ ] *(Se convertido)* Todas as lacunas `CONV-xx` de `/spec-trd` e riscos/alertas técnicos relevantes (Seções 7 e 8 de `Docs/CONTEXTO_CONVERSAO.md`) foram esclarecidos com o usuário, respeitando a confiabilidade da Seção 2 (e com alerta/confirmação explícita caso o usuário tenha optado por aproveitar algum doc `Desatualizada` ou módulo ignorado).
- [ ] Todos os blocos aplicáveis ao perfil (`Enxuto` ou `Completo`) foram cobertos e qualquer conflito com BRD/PRD foi alinhado e sincronizado com o aval do usuário.
- [ ] Eventuais pendências externas (`PEN-xx`) estão registradas com criticidade e o usuário foi alertado caso haja item `Bloqueante` (que impede a aprovação final do TRD).

---

## 4. Estrutura Padrão do `Docs/TRD.md`

O arquivo `Docs/TRD.md` deve servir como especificação técnica direta e rastreável para o `PLANO_IMPLANTACAO.md` e para a fase de codificação:

```markdown
# TRD — Technical Requirements Document: [Nome do Projeto]

* **Versão:** 1.0
* **Data:** YYYY-MM-DD
* **Origem:** Novo Projeto | Projeto Convertido (`Docs/CONTEXTO_CONVERSAO.md`)
* **Perfil do Projeto:** Enxuto | Completo
* **Pasta do Código-Fonte (Repositório Git):** `./<nome-do-repositorio>/` *(repositório Git isolado — ignora `Docs/` e `.agents/`)*
* **Referências:** [BRD.md](./BRD.md) (v1.0) | [PRD.md](./PRD.md) (v1.0 ou Dispensado conforme Seções 8.4 e 13 do BRD)
* **Outros Documentos Analisados:** [listar arquivos adicionais lidos, ou "Nenhum"]
* **Status:** Em Revisão | Aprovado

---

## 1. Visão Geral da Arquitetura [Obrigatória]
Descrição objetiva do estilo arquitetural escolhido (ex.: monólito modular, full-stack web, SPA + API REST, CLI modular), racional da escolha e diagrama simples em Mermaid (`flowchart LR` ou `flowchart TD`) mostrando os principais componentes e fluxos de dados.

## 2. Requisitos Técnicos e Não Funcionais [Obrigatória]
*(Traduz os `RNF-xx` observáveis do PRD e demais restrições técnicas em metas mensuráveis.)*
| ID | Categoria | Requisito Técnico Mensurável | Origem (BRD/PRD) |
| :--- | :--- | :--- | :--- |
| RT-01 | Desempenho / Escala / Compatibilidade / Ambiente / Custo / Disponibilidade | ... | RNF-01 / RF-01 / RES-01 |

## 3. Stack Tecnológica [Obrigatória]
| Camada | Tecnologia / Versão Alvo | Papel no Projeto | Justificativa |
| :--- | :--- | :--- | :--- |
| Linguagem / Runtime | ... | ... | ... |
| Framework / UI | ... | ... | ... |
| Banco de Dados / Persistência | ... | ... | ... |
| Bibliotecas-Chave (Validação, ORM, Auth) | ... | ... | ... |
| Testes | ... | ... | ... |
| Hospedagem / Deploy | ... | ... | ... |

## 4. Decisões Arquiteturais (ADRs) [Obrigatória — concisa no Enxuto]
| ID | Decisão | Alternativas Consideradas | Motivo da Escolha e Trade-offs |
| :--- | :--- | :--- | :--- |
| ADR-01 | ... | ... | ... |

## 5. Diretrizes de Uso da Stack e Padrões Técnicos [Obrigatória — enxuta no Enxuto / detalhada por camada no Completo]
Define **como** cada tecnologia escolhida deve ser utilizada na Fase 3 para manter consistência arquitetural e evitar código improvisado.

| ID | Tecnologia / Camada | Como Utilizar (Padrão Obrigatório) | O que Evitar (Anti-padrão) |
| :--- | :--- | :--- | :--- |
| DIR-01 | ... | ... | ... |

* **Organização e Separação de Camadas:** onde ficam regras de negócio (`RN-xx`), acesso a dados, interface e integrações.
* **Validação e Tratamento de Erros:** como validar entradas na fronteira e padronizar erros retornados.
* **Convenções de Código e Qualidade:** tipagem, linting/formatação e regras de nomenclatura.

## 6. Estrutura de Pastas e Componentes [Obrigatória]
Árvore prevista separando explicitamente o workspace SDD (fora do Git do produto) e a pasta dedicada do repositório de código-fonte (`./<nome-do-repositorio>/`, onde `git init` é inicializado), seguida da tabela de responsabilidades *(em projetos convertidos, indicar o estado `[Baseline]`, `[Parcial / Ajuste]` ou `[A Construir]`)*:

```text
<workspace-sdd>/                 # Fora do Git do produto
├── AGENTS.md / .agents/         # Governança e skills SDD
├── Docs/                        # Documentação SDD (BRD, PRD, TRD, PLANO, STATUS, sessoes, auditorias)
└── <nome-do-repositorio>/       # Repositório Git exclusivo do código-fonte (`git init` aqui dentro)
    ├── .git/
    ├── .gitignore
    ├── README.md                # README técnico do repositório de código
    ├── src/
    └── tests/
```

| ID | Componente / Módulo | Caminho Previsto | Responsabilidade | Origem (RF / TEL / FLX / RN) |
| :--- | :--- | :--- | :--- | :--- |
| COMP-01 | ... *(ex.: `[Baseline]` / `[Ajuste]` / `[A Construir]` se convertido)* | `./<nome-do-repositorio>/src/...` | ... | RF-01, TEL-01, RN-01 |

## 7. Modelo de Dados e Persistência [Obrigatória se houver persistência]
*(Em projetos convertidos, indicar se cada entidade é `[Baseline]`, `[Ajuste]` ou `[Nova]`.)*
### ENT-01: [Nome da Entidade]
* **Campos principais:** `id`, `...` (tipo, obrigatoriedade, índices e restrições)
* **Relacionamentos:** ...
* **Regras vinculadas:** RN-xx / RF-xx

* **Arquivos, Cache e Tarefas Assíncronas (se aplicável):** ...
* **Migrações, Concorrência e Backup [Completo]:** ...

## 8. Contratos de API e Integrações Externas [Obrigatória se houver APIs/Integrações]
*(Em projetos convertidos, indicar se cada contrato é `[Baseline]`, `[Ajuste]` ou `[Novo]`.)*
| ID | Tipo (Interna / Externa) | Endpoint / Serviço | Propósito | Autenticação | Contingência / Erro | Origem (RF / TEL / RN) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| INT-01 | ... | ... | ... | ... | ... | RF-01, TEL-01 |

## 9. Segurança Base Estrutural e Fronteira Pós-MVP [Obrigatória]
* **Autenticação e Sessão:** ...
* **Autorização:** como a matriz de permissões (`PER-xx`) do PRD/BRD será aplicada no código.
* **Controles Base (`SEC-xx`):** gestão de segredos via variáveis de ambiente (`.env` fora do Git dentro de `./<nome-do-repositorio>/`), validação de entrada, hash/proteção básica de dados sensíveis e não exposição de segredos em logs *(e eventuais correções estruturais base originadas na Seção 7 do dossiê de conversão, sem expor valores)*.
* **Escopo Reservado para Iterações Pós-Primeira Versão (Fase 3.3 — `/auditoria-qa`):** hardening avançado, varredura de vulnerabilidades (`VUL-xx`), políticas finas de proteção e revisão aprofundada de segurança e UX após o MVP funcional.

## 10. Estratégia de Testes e Validação [Obrigatória]
*(Todos os comandos executados a partir de `./<nome-do-repositorio>/`.)*
* **Testes Unitários:** o que será coberto (especialmente `RN-xx`).
* **Testes de Integração / E2E:** como os Critérios de Aceite BDD de sucesso e erro (**`CA-xx.x`**, incluindo cenários de **`Baseline`** contra regressão) e o *Definition of Done* de Produto (no Completo) — ou fluxos da Seção `8.4` do BRD — serão verificados.
* **Comandos padrão de verificação (em `./<nome-do-repositorio>/`):** build, lint, typecheck e testes.

## 11. Ambiente, Configuração, Git e Deploy [Obrigatória — detalhada no Completo]
* **Repositório Git e Isolamento da Documentação:** `git init` inicializado exclusivamente dentro de `./<nome-do-repositorio>/`, ignorando `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md` e `CLAUDE.md`; `./<nome-do-repositorio>/README.md` dedicado ao código-fonte *(ou estratégia acordada caso projeto legado possua `.git/` na raiz)*.
* **Variáveis de ambiente necessárias** (nomes e finalidade — **nunca** valores reais).
* **Como executar localmente** (passo a passo a partir de `./<nome-do-repositorio>/` e dependências).
* **Estratégia de build, deploy e CI/CD.**

## 12. Observabilidade e Tratamento de Erros [Completo]
* Padrão de logs estruturados, códigos de erro, healthcheck e monitoramento.

## 13. Rastreabilidade Técnica [Completo]
| Origem (RF / RNF / TEL / RN / RT) | Componentes (`COMP-xx`) | Entidades (`ENT-xx`) | Integrações (`INT-xx`) | Diretrizes (`DIR-xx`) |
| :--- | :--- | :--- | :--- | :--- |
| RF-01 / TEL-01 | COMP-01 | ENT-01 | — | DIR-01 |

## 14. Pendências Técnicas em Aberto [Obrigatória se houver itens]
| ID | Pendência `[A validar]` | Criticidade (Bloqueante / Não Bloqueante) | Responsável | Impacto Técnico |
| :--- | :--- | :--- | :--- | :--- |
| PEN-01 | ... | Bloqueante | ... | ... |

## 15. Aprovação e Encaminhamento [Obrigatória]
* **Aprovado por:** [Usuário] em YYYY-MM-DD
* **Sincronização com BRD/PRD:** Sem alterações necessárias | `Docs/PRD.md` e/ou `Docs/BRD.md` atualizados em YYYY-MM-DD
* **Fechamento de Lacunas de Conversão (`CONV-xx`):** Não aplicável (Projeto Novo) | Todas as `CONV-xx` de `/spec-trd` resolvidas
* **Próxima etapa:** Plano de Implantação (`/plano-implantacao` — Fase 3.1) | Auditoria de Baseline (`/auditoria-qa` — Projeto Convertido em Produção)
```

---

## 5. Critérios de Qualidade, Portão de Aprovação e Handoff

Antes de marcar o `Docs/TRD.md` como **Aprovado** e atualizar `Docs/STATUS.md`, o agente deve validar rigorosamente este checklist:

- [ ] A definição técnica resultou de leitura prévia abrangente + entrevista ativa e debate com o usuário (ou proposta didática aprovada), nunca de geração unilateral sem perguntas.
- [ ] `Docs/BRD.md` e `Docs/PRD.md` (quando não dispensado formalmente) estão com status `Aprovado` e 100% sincronizados com o TRD.
- [ ] A **pasta dedicada do código-fonte (`./<nome-do-repositorio>/`)** e o **versionamento Git isolado da documentação SDD** (ou estratégia acordada para legado) estão explicitamente documentados nas Seções 6, 10 e 11.
- [ ] Todos os requisitos `MVP (Essencial)` *(e `Baseline (Em Produção)` / `MVP (Ajuste)` / `MVP (Novo)` se convertido)* (`RF-xx`), fluxos (`FLX-xx`), telas/estados (`TEL-xx`) e `RNF-xx` do PRD (ou BRD + Seção `8.4`, quando o PRD for dispensado) possuem solução técnica prevista no TRD, sem antecipar itens `Pós-MVP (v2+)`.
- [ ] Todos os IDs (`RT-xx`, `ADR-xx`, `DIR-xx`, `COMP-xx`, `ENT-xx`, `INT-xx`, `SEC-xx`, `PEN-xx`) são únicos e consistentes.
- [ ] A stack escolhida é proporcional ao perfil do projeto (sem *over-engineering* nem reescritas *big bang* desnecessárias) e a Seção 5 define claramente **como** cada tecnologia deve ser utilizada e quais anti-padrões evitar na Fase 3.
- [ ] A segurança cobre a linha de base estrutural sem travar o MVP, com itens aprofundados (`VUL-xx`) explicitamente reservados para iterações pós-primeira versão (Fase 3.3 — `/auditoria-qa`).
- [ ] Nenhum segredo real (senhas, chaves de API, tokens) está escrito no documento.
- [ ] A estratégia de testes cobre `RN-xx` e os cenários BDD de sucesso e erro (`CA-xx.x`, incluindo `Baseline`) do PRD (e DoD de Produto no Completo), e a estrutura de pastas e comandos padrão de execução/verificação (a partir de `./<nome-do-repositorio>/`) estão definidos.
- [ ] *(Se convertido)* Todas as lacunas `CONV-xx` de `/spec-trd` (Seção 8 de `Docs/CONTEXTO_CONVERSAO.md`) foram resolvidas (convertidas em itens do TRD, descartadas com o usuário ou promovidas a `PEN-xx`), sem assumir automaticamente docs marcados como `Desatualizada` na Seção 2 ou módulos ignorados (salvo uso expressamente confirmado pelo usuário após alerta).
- [ ] **Portão de bloqueio:** existem **zero** pendências `PEN-xx` marcadas como `Bloqueante` em aberto na Seção 14.
- [ ] O usuário revisou o arquivo `Docs/TRD.md` e aprovou explicitamente seu conteúdo.

### Encaminhamento e Handoff (Chats Separados)
Somente após aprovação explícita do usuário:
1. Atualizar `Status` para `Aprovado` e preencher a Seção 15 de `Docs/TRD.md`.
2. Atualizar `Docs/STATUS.md` registrando `Docs/TRD.md` como `Aprovado`, o caminho da pasta do repositório (`./<nome-do-repositorio>/`), eventuais pendências não bloqueantes qualificadas (`TRD/PEN-xx`) e o próximo comando pronto:
   * *Projeto novo ou convertido em andamento:* **`/plano-implantacao`** (Fase 3.1).
   * *Projeto convertido já em produção (`Baseline`):* **`/auditoria-qa`** (*Auditoria de Baseline*) ou **`/plano-implantacao`** (para planejar evolução `v2+`).
3. Orientar o usuário a executar `/encerrar` neste chat, **abrir um chat novo e limpo** acionando diretamente a próxima skill, e lembrar que o chat fixo `/init-projeto` permanece disponível como Torre de Controle para acompanhar o projeto.
