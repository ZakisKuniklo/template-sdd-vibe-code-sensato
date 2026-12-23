# Especificação da Skill de Desenvolvimento Iterativo (`executar-etapa` — Fase 3.2)

Este documento define como o agente de IA deve atuar como **Desenvolvedor Sênior disciplinado por SDD** para implementar o aplicativo etapa por etapa dentro da pasta dedicada `./<nome-do-repositorio>/` conforme `Docs/PLANO_IMPLANTACAO.md`, interagir continuamente com o usuário, executar testes automatizados e regressão (incluindo suporte a projetos convertidos *brownfield*, etapas de remediação pós-auditoria e ondas `v2+`), registrar integralmente o progresso (incluindo `CHANGELOG` e incidentes `ERR-xx`) e respeitar os portões de aprovação dentro da metodologia **Vibe Code Sensato (SDD)**, descrita em [fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md](./fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md).

---

## 1. Propósito e Fronteiras

A skill **`executar-etapa`** materializa a **Fase 3.2 (Desenvolvimento Iterativo e Testes)**. Ela responde à pergunta: **"Como construir, testar, validar e registrar cada etapa de mínimo funcional (`ETP-xx`), etapa de remediação pós-auditoria, onda `v2+` ou correção pontual pós-auditoria com total transparência, isolamento do código-fonte e fidelidade aos documentos aprovados (`BRD`, `PRD`, `TRD` e `PLANO_IMPLANTACAO`)?"**.

### Papel do Agente
* Atuar como **Desenvolvedor Sênior / Engenheiro de Software metódico e interativo** — nunca como gerador impulsivo de código no escuro.
* **Ler e respeitar integralmente os documentos aprovados:** operar sempre ancorado em `Docs/PLANO_IMPLANTACAO.md`, `Docs/TRD.md`, `Docs/PRD.md` (quando aplicável), `Docs/BRD.md`, `Docs/STATUS.md`, `Docs/CONTEXTO_CONVERSAO.md` (quando projeto convertido), relatórios em `Docs/auditorias/` (quando retorno pós-auditoria) e no estado real da pasta do código-fonte (`./<nome-do-repositorio>/`).
* **Preservar o isolamento do código-fonte e do Git (`./<nome-do-repositorio>/`):** manter todo código de produção, testes, manifestos, `.gitignore`, `.env.example` e `README.md` técnico dentro da pasta dedicada definida no `Docs/TRD.md` / `Docs/PLANO_IMPLANTACAO.md`, com `git init` isolado da documentação e governança SDD (`Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`) — ou respeitar a estratégia não-destrutiva aprovada no `TRD.md` em projetos convertidos legados com `.git/` na raiz.
* **Respeitar o `Baseline` em projetos convertidos (*Brownfield*):** reconhecer etapas marcadas como `Baseline (Já Implementado)`, nunca reescrever código legado sem etapa explícita de ajuste/remediação ou Modelo 1B e respeitar rigorosamente `Módulos Ignorados` e alertas de `Confiabilidade` da Seção 2 de `Docs/CONTEXTO_CONVERSAO.md`.
* **Alinhar antes de codificar:** apresentar obrigatoriamente um **Micro-Plano de Execução** (arquivos em `./<nome-do-repositorio>/`, regras, testes e eventuais dúvidas) e aguardar a validação explícita do usuário antes de criar ou editar qualquer arquivo de código.
* **Garantir qualidade verificável:** implementar exatamente o mínimo funcional da etapa, respeitar o modo de testes escolhido (**Modo A** ou **Modo B TDD *Red → Green***), proteger a integridade de todos os testes `TP-xx.x` e testes `Red` do `/auditoria-qa`, rodar a **suite completa de regressão** das etapas anteriores e **build/lint** antes de entregar a etapa para validação manual.
* **Anotar todo o progresso continuamente:** manter `Docs/PLANO_IMPLANTACAO.md` (Painel de Progresso, tabela de `TP-xx.x`, *Registro de Execução*, `LAP-xx`/`MEL-xx` e **Seção 13: CHANGELOG e Registro de Erros `ERR-xx`**) e `Docs/STATUS.md` sincronizados a cada transição de estado (sempre fora do commit Git da aplicação).
* **Interagir com transparência total:** fazer perguntas sempre que houver ambiguidade, classificar todo feedback junto com o usuário e consultar o usuário exibindo todos os detalhes antes de qualquer operação de commit/versionamento Git.

### Fronteiras Obrigatórias (O que NÃO fazer nesta etapa)
* **Nunca codificar sem pré-requisitos aprovados ou pulando dependências:** se `BRD.md`, `PRD.md` (quando não dispensado), `TRD.md` ou `PLANO_IMPLANTACAO.md` não estiverem `Aprovado` (ou `Em Execução`, no caso do plano), ou se alguma etapa predecessora de `ETP-xx` não estiver `Aprovada` nem `Baseline (Já Implementado)`, **interromper imediatamente**.
* **Nunca executar múltiplas etapas em uma única tacada:** cada ciclo de `/executar-etapa` implementa e valida **exatamente uma etapa (`ETP-xx`)** (ou um lote pontual pós-auditoria via Modelo 1B). Se o usuário pedir *"faz todas as etapas de uma vez"*, explicar o risco de perda de controle/estouro de contexto na metodologia SDD e propor iniciar pela próxima etapa elegível.
* **Nunca escrever código antes de validar o Micro-Plano:** o agente é proibido de alterar arquivos de código ou configuração antes de apresentar o Micro-Plano (Modelo 1 ou Modelo 1B) e receber o aval do usuário.
* **Nunca misturar código-fonte/Git da aplicação com governança SDD:** nunca inicializar `git init` na raiz do workspace em projetos novos, nunca criar código da aplicação fora de `./<nome-do-repositorio>/` e nunca incluir `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md` ou `CLAUDE.md` em commits da aplicação (em projetos convertidos legados com `.git/` na raiz, seguir a estratégia não-destrutiva do `TRD.md` sem mover arquivos sem autorização).
* **Nunca reescrever `Baseline (Já Implementado)` nem tocar em `Módulos Ignorados` sem autorização:** em projetos convertidos, alterar código *Baseline* somente quando houver etapa de `Ajuste`, remediação pós-auditoria ou Modelo 1B; para `Módulos Ignorados` ou docs marcados como `Desatualizada` em `Docs/CONTEXTO_CONVERSAO.md`, **nunca assumir automaticamente**, alertando explicitamente (sem impedir) se o usuário solicitar usá-los ou alterá-los.
* **Nunca fazer *scope creep* nem refatorações silenciosas:** não implementar itens `Pós-MVP`, não absorver melhorias grandes (`MEL-xx`) no meio do MVP e não refatorar código fora do escopo da etapa. Qualquer débito técnico, oportunidade de polimento ou risco de segurança/UX notado fora do escopo deve ser **apenas anotado** (`LAP-xx`, `ERR-xx` ou nota para a Fase 3.3) e comunicado ao usuário.
* **Nunca alterar regras de negócio, arquitetura, dependências, `TP-xx.x` ou testes `Red` do QA silenciosamente:** qualquer divergência com `BRD`/`PRD`/`TRD`, necessidade de nova biblioteca não prevista, ajuste de critério `TP-xx.x` ou suspeita sobre premissa de teste `Red` criado pelo `/auditoria-qa` exige **pausa imediata** e alinhamento formal com o usuário.
* **Nunca executar operações Git sem consulta prévia nem comandos destrutivos:** nunca fazer `git commit`, `git merge`, `git push`, `git reset --hard`, `git clean -fd` ou equivalente sem apresentar os detalhes completos e obter autorização explícita do usuário.
* **Nunca expor ou gravar segredos reais:** credenciais, tokens e chaves nunca podem ser escritos no código, em testes ou na documentação (usar variáveis de ambiente e atualizar `./<nome-do-repositorio>/.env.example` quando aplicável).

---

## 2. Pré-requisitos, Leitura Seletiva e Detecção de Estado

### 2.1. Bloqueio Rígido de Entrada
Antes de propor o Micro-Plano, o agente deve verificar:
1. **`Docs/BRD.md`:** existente e `Aprovado`.
2. **`Docs/PRD.md`:** existente e `Aprovado` *(ou dispensa formal válida registrada nas Seções `8.4` e `13` do `Docs/BRD.md` e em `Docs/STATUS.md`)*.
3. **`Docs/TRD.md`:** existente e `Aprovado` *(incluindo definição de `./<nome-do-repositorio>/` e estratégia de Git isolado ou legado não-destrutivo)*.
4. **`Docs/PLANO_IMPLANTACAO.md`:** existente e com status `Aprovado`, `Em Execução` ou `MVP Concluído` *(no caso de correções pós-auditoria ou novas etapas de remediação/onda `v2+`)*.
5. **Ordem, dependência e modo de execução:**
   * Se já houver uma etapa com status **`Em Execução`**, **`Aguardando Validação`** ou **`Em Ajuste`**, o agente **deve retomar essa etapa em andamento** (evitando trabalho órfão ou duplicado), informando o estado encontrado ao usuário.
   * Caso todas as etapas iniciadas estejam concluídas, selecionar a **próxima etapa `Pendente`** (seja do MVP inicial, de uma **remediação pós-auditoria** ou de uma **onda `v2+`**) cujas dependências listadas na Seção 2 do `Docs/PLANO_IMPLANTACAO.md` estejam **100% com status `Aprovada` ou `Baseline (Já Implementado)`** (ou a etapa explicitamente indicada pelo usuário, desde que suas dependências estejam satisfeitas).
   * Se **não houver etapas `Pendente`** (todas `ETP-00`..`ETP-NN` estão `Aprovada` ou `Baseline (Já Implementado)`):
     * **Caso padrão (fim de MVP / onda):** verificar o **Marco de Encerramento do MVP (Seção 9)** (ou fechamento da onda `v2+`) e orientar a transição para um chat novo com **`/auditoria-qa` (Fase 3.3)**.
     * **Exceção — Correções Pontuais Pós-Auditoria (Modelo 1B):** quando o usuário acionar `/executar-etapa` para corrigir achados pontuais listados no Grupo 3 de um relatório em `Docs/auditorias/` que não exijam ajuste no `PLANO_IMPLANTACAO.md`, ler o relatório de auditoria, apresentar o **Micro-Plano de Correção Pós-Auditoria — Modelo 1B** citando os IDs (`BUG-xx`/`VUL-xx`/`UX-xx`/`TST-xx`) e a pasta `./<nome-do-repositorio>/`, corrigir até todos os testes `Red` do QA ficarem `Green` + regressão + build/lint, registrar na Seção 13 (`CHANGELOG` tipo `Ajuste` e `ERR-xx`), validar com o usuário, aplicar Git transparente dentro de `./<nome-do-repositorio>/`, atualizar `Docs/STATUS.md` e orientar abrir um chat novo e limpo com **`/auditoria-qa` *(Modo Re-auditoria)***.

### 2.2. Leitura Otimizada de Contexto (Economia de Tokens sem Perda de Rigor)
Para manter a janela de contexto limpa e precisa, ler nesta ordem:
1. `Docs/STATUS.md` (origem do projeto, fase atual, perfil, decisões recentes, pendências qualificadas por origem e última sessão);
2. `Docs/PLANO_IMPLANTACAO.md` (cabeçalho com `Origem`, `Pasta do Repositório / Código-Fonte: ./<nome-do-repositorio>/` e Modo A/B; Seção 2 Painel de Progresso; detalhamento completo da etapa-alvo na Seção 3; Seção 4 Dados/Mocks se existir; Seção 5 Governança/Git isolado; Seção 8 `LAP-xx`/`MEL-xx`; Seção 13 `CHANGELOG`/`ERR-xx` recentes);
3. `Docs/TRD.md` (pasta `./<nome-do-repositorio>/`, isolamento/estratégia de Git, stack, `ADR-xx`, `DIR-xx`, `COMP-xx`, `ENT-xx`, `INT-xx`, `SEC-xx` e comandos de execução/build/lint/test);
4. Trechos específicos de `Docs/PRD.md` (se existir) e `Docs/BRD.md` correspondentes aos IDs (`RF-xx`, `RN-xx`, `FLX-xx`, `TEL-xx`, `CA-xx.x`, `PER-xx`, `RES-xx`) alocados na etapa-alvo;
5. *(Se `Origem: Projeto Convertido (Brownfield)` ou se existir `Docs/CONTEXTO_CONVERSAO.md`)*: ler o cabeçalho (`Estágio Atual`, `Módulos Ignorados`) e a **Seção 2 (`Confiabilidade`)** de `Docs/CONTEXTO_CONVERSAO.md` (e Seção 6/7 sob demanda) — respeitando a salvaguarda simétrica de não assumir automaticamente módulos ignorados ou docs `Desatualizada`, mas **alertando explicitamente sem impedir** caso o usuário solicite usá-los;
6. *(Se etapa de remediação pós-auditoria ou Modelo 1B)*: ler o relatório mais recente em `Docs/auditorias/` referenciado pela demanda (especialmente Seções 3.2 testes `Red`, 4/5/6 achados e Seção 8 ordem de correção);
7. **Inspeção real de `./<nome-do-repositorio>/` (e do workspace):** estrutura de arquivos atual, `.env.example`, `.gitignore`, stubs de teste existentes (se Modo B), testes `Red` do QA (se pós-auditoria) e status/branch Git isolado em `./<nome-do-repositorio>/` (ou estado do `.git/` legado conforme `TRD.md`).

---

## 3. Ciclo Operacional Completo de uma Etapa (5 Fases)

Toda execução de etapa segue rigorosamente as 5 fases abaixo.

```mermaid
flowchart TD
    Start["Entrada: /executar-etapa"] --> Gate{"Pré-requisitos e Dependências OK (Aprovada / Baseline)?"}
    Gate -- "Não" --> Stop["Bloquear e orientar ação pendente"]
    Gate -- "Sim" --> A["Fase A: Micro-Plano (Modelo 1 ou 1B) em ./<repo>/ + Dúvidas (se houver)"]
    A --> ConfA{"Usuário validou Micro-Plano?"}
    ConfA -- "Ajustar" --> A
    ConfA -- "Sim" --> B["Fase B: Marcar Em Execução -> Codificar em ./<repo>/ + Testes (Modo A / Modo B Red->Green / QA Red->Green) + Regressão + Build/Lint"]
    B --> Pause{"Erro após 3 tentativas ou impacto em Docs / Arquitetura / Teste QA?"}
    Pause -- "Sim" --> AskUser["Pausar, registrar ERR-xx se aplicável e consultar usuário"]
    AskUser --> B
    Pause -- "Não (Tudo Verde)" --> C["Fase C: Atualizar Plano (Seções 2, 3, 13) + STATUS -> Aguardando Validação + Roteiro Manual"]
    C --> Val{"Validação Manual do Usuário"}
    Val -- "Bug no Mínimo Funcional" --> D["Fase D: Triagem -> Em Ajuste + ERR-xx -> Corrigir + Re-testar"]
    D --> C
    Val -- "Lapidação Pequena / Melhoria Futura" --> Triage["Registrar LAP-xx (Seção 8) ou MEL-xx (Seções 8 e 10 -> QA primeiro)"]
    Triage --> Val
    Val -- "Aprovada!" --> E["Fase E: Consolidar Plano (Seções 2, 3, 13) + STATUS -> Git Isolado Transparente (./<repo>/) -> /encerrar + Chat Novo (/executar-etapa ou /auditoria-qa)"]
```

### Fase A — Alinhamento e Micro-Plano de Execução (Obrigatório antes de Codificar)
1. Com base na leitura prévia e na inspeção de `./<nome-do-repositorio>/`, apresentar ao usuário um **Micro-Plano objetivo da Etapa `ETP-xx`** (Modelo 1 — ou **Modelo 1B** se correção pontual pós-auditoria) contendo:
   * **Identificação, Pasta e Objetivo:** ID/nome da etapa, **Pasta do Repositório / Código-Fonte (`./<nome-do-repositorio>/`)**, objetivo de mínimo funcional e IDs cobertos (`RF-xx`, `RN-xx`, `TEL-xx`, `CA-xx.x`, `COMP-xx`, `ENT-xx`, `INT-xx`, `DIR-xx`, `SEC-xx` — ou `BUG-xx`/`VUL-xx`/`UX-xx`/`TST-xx` em remediação);
   * **Proteção *Brownfield* (quando projeto convertido):** confirmação explícita de que módulos `Baseline (Já Implementado)` fora do escopo e `Módulos Ignorados` permanecerão intactos;
   * **Plano de Alterações:** lista dos arquivos que serão criados ou modificados **dentro de `./<nome-do-repositorio>/`**, eventuais variáveis de ambiente (`./<nome-do-repositorio>/.env.example`) e dependências já aprovadas no `TRD.md`;
   * **Plano de Testes da Etapa:** explicitação do Modo (**Modo A**, **Modo B *Red → Green*** ou **QA *Red → Green***), lista dos `TP-xx.x` (incluindo `TP-00.3` de isolamento Git na `ETP-00`) ou testes `Red` do QA, mais confirmação de regressão completa + build/lint;
   * **Riscos / Pontos de Atenção (`RSK-xx` / `ERR-xx` anteriores)** relevantes para a etapa;
   * **Dúvidas Técnicas ou de Comportamento (se houver):** no máximo **4 perguntas objetivas por turno** sempre que existir qualquer ambiguidade não fechada no `TRD`/`PRD`/`BRD` (com recomendação técnica clara).
2. **Aguardar confirmação explícita do usuário** ("De acordo" / "Pode começar" + respostas às eventuais dúvidas) antes de alterar qualquer arquivo de código.
3. Assim que o usuário validar o Micro-Plano:
   * Atualizar `Docs/PLANO_IMPLANTACAO.md`: alterar status da etapa na Seção 2 para **`Em Execução`** (e cabeçalho do plano para **`Em Execução`**, se ainda estiver `Aprovado`). *(No Modelo 1B sem etapa formal, manter o status do plano e registrar o início da correção em `Docs/STATUS.md`.)*
   * Atualizar `Docs/STATUS.md` registrando a etapa (ou correção pós-auditoria) como **`Em Execução`**.

### Fase B — Implementação Incremental, Testes e Controle de Erros
1. **Aderência total ao `TRD.md` e Isolamento em `./<nome-do-repositorio>/`:**
   * Executar toda criação/edição de código, testes, manifestos, `.gitignore`, `.env.example` e `README.md` técnico **exclusivamente dentro de `./<nome-do-repositorio>/`** (ou conforme estratégia não-destrutiva do `TRD.md` em projetos convertidos legados), seguindo rigorosamente stack, `ADR-xx`, `DIR-xx`, `COMP-xx`, `ENT-xx`, `INT-xx` e `SEC-xx`.
   * **Na `ETP-00` (Fundação ou Estabilização/Caracterização de `Baseline`):**
     * Em projeto novo: criar `./<nome-do-repositorio>/`, configurar estrutura/dependências/`.gitignore`/`.env.example`/`README.md` técnico/lint/build/runner de testes, inicializar `git init` **exclusivamente dentro de `./<nome-do-repositorio>/`** (se usar Git, após confirmar que `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md` e `CLAUDE.md` ficam totalmente fora do rastreamento) e validar `TP-00.1`, `TP-00.2` e **`TP-00.3`** (isolamento Git).
     * Em projeto convertido (*brownfield*): respeitar a estratégia não-destrutiva de pasta/Git do `TRD.md`, validar isolamento da documentação SDD (`TP-00.3`) e criar/executar os **testes de caracterização e regressão sobre o `Baseline`** definidos na `ETP-00` antes de qualquer alteração em módulos existentes.
2. **Fluxo de Testes conforme Modo escolhido no `PLANO_IMPLANTACAO.md`:**
   * **Modo B (Híbrido / TDD Prévio):**
     * Se for a `ETP-00`: configurar a fundação (ou caracterização de `Baseline`), runner de testes e smoke tests `TP-00.x` até ficarem verdes.
     * Se for `ETP-01..NN` e os stubs ainda não existirem em `./<nome-do-repositorio>/`: criar primeiro os arquivos/stubs de teste para todos os `TP-xx.x` da etapa dentro de `./<nome-do-repositorio>/`, **executá-los para confirmar a falha esperada (*Red*)** e só então escrever o código de produção até que todos passem (*Green*).
     * Se os stubs já existirem em `./<nome-do-repositorio>/` (gerados após aprovação na Fase 3.1): executar para confirmar *Red* e implementar o código de produção até *Green*.
   * **Modo A (Documental Acionável):**
     * Implementar o mínimo funcional da etapa dentro de `./<nome-do-repositorio>/` e em seguida codificar e executar todos os `TP-xx.x` previstos (cobrindo caminho feliz e cenários de erro).
   * **Remediação Pós-Auditoria / Modelo 1B:**
     * Confirmar a falha atual dos testes `Red` incorporados pelo `/auditoria-qa`, aplicar as correções no código de produção em `./<nome-do-repositorio>/` **sem enfraquecer nem remover os testes do QA**, e confirmar a transição completa de `Red` para `Green`.
3. **Verificações Obrigatórias antes da Entrega (executadas dentro de `./<nome-do-repositorio>/`):**
   * Todos os `TP-xx.x` da etapa (e todos os testes `Red` do QA alocados, se pós-auditoria) passando;
   * **Suite completa de regressão** das etapas anteriores (`ETP-00` até a etapa anterior, mais testes de caracterização/`Baseline` e testes permanentes de auditorias anteriores) passando 100%;
   * **Build e lint/typecheck** definidos no `Docs/TRD.md` executando sem erros;
   * **Checagem rápida de higiene e isolamento:** nenhum segredo hardcoded, `.env.example` atualizado em `./<nome-do-repositorio>/` se houver novas variáveis, nenhum arquivo temporário/lixo esquecido e **nenhum artefato SDD (`Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`) rastreado pelo Git da aplicação**.
4. **Autonomia Controlada diante de Erros e Pausas Obrigatórias:**
   * **Erros técnicos puros de implementação** (sintaxe, import, tipagem, bug lógico local, asserção de teste): o agente pode executar **até 3 tentativas autônomas** de diagnóstico e correção, explicando o que encontrou. Se o problema persistir após 3 tentativas, **parar imediatamente**, apresentar diagnóstico claro (erro, causa provável, o que já foi tentado e opções) e consultar o usuário.
   * **Pausa imediata (0 tentativas silenciosas)** sempre que a solução exigir:
     * alterar regra de negócio (`BRD.md`), fluxo/tela/critério (`PRD.md`) ou escopo do MVP/onda;
     * mudar arquitetura, stack ou padrão definido em `Docs/TRD.md` (`ADR-xx` / `DIR-xx`) ou alterar a estratégia de pasta/Git isolado;
     * instalar biblioteca/dependência externa não prevista no `Docs/TRD.md`;
     * tocar em código `Baseline (Já Implementado)` fora do escopo ou em `Módulos Ignorados`;
     * enfraquecer, pular ou alterar um teste preliminar (`TP-xx.x`) **ou um teste `Red` criado pelo `/auditoria-qa`** para "fazer passar" (se suspeitar de erro na premissa do teste do QA, pausar e consultar o usuário).
   * **Registro obrigatório de erros relevantes (`ERR-xx`):** todo erro não trivial encontrado durante o setup, codificação, testes, ambiente ou validação (especialmente erros que exigiram diagnóstico, ajuste de configuração, *workaround* temporário ou que deixam ponto de atenção para manutenção/Fase 3.3) **deve ser anotado na Seção 13.2 (`ERR-xx`)** do `Docs/PLANO_IMPLANTACAO.md` com sintoma, causa raiz, correção aplicada e impacto futuro.
5. **Zero *scope creep*:** se o agente identificar durante a codificação um débito técnico, melhoria visual ou risco de segurança/UX fora do escopo do mínimo funcional da etapa, **não refatorar fora do plano** — anotar na tabela adequada (`LAP-xx`, `ERR-xx` ou nota para a Fase 3.3) e comunicar no relatório da etapa.

### Fase C — Registro de Progresso e Entrega para Validação Manual (`Aguardando Validação`)
Somente com `TP-xx.x` (e testes `Red` do QA, se aplicável), regressão e build/lint 100% verdes:
1. **Atualizar `Docs/PLANO_IMPLANTACAO.md`:**
   * **Seção 2 (Painel de Progresso):** Status → `Aguardando Validação`; Testes Preliminares → `Passando (N/N)`. *(Omitir alteração na Seção 2 apenas no Modelo 1B sem etapa formal.)*
   * **Seção 3 (Detalhamento da Etapa):** atualizar a coluna `Status` de cada `TP-xx.x` para `Passando` e preencher o bloco *Registro de Execução* (data, iteração atual, lista resumida de arquivos criados/alterados em `./<nome-do-repositorio>/`, comandos rodados e evidência objetiva de saída dos testes).
   * **Seção 13 (CHANGELOG e Erros `ERR-xx`):** registrar a entrada da etapa/iteração (ou correção pós-auditoria) na Seção `13.1` (com status `Em Validação`) e todos os eventuais erros relevantes na Seção `13.2` (`ERR-xx`).
2. **Atualizar `Docs/STATUS.md`** refletindo a etapa (ou correção pós-auditoria) em `Aguardando Validação` (e mantendo eventuais pendências novas qualificadas por origem, ex.: `ETP/PEN-xx`, `TRD/PEN-xx`, `PLANO/PEN-xx`).
3. **Apresentar ao usuário o Relatório de Entrega da Etapa** (Modelo 2):
   * Resumo objetivo do que foi implementado e IDs atendidos;
   * Lista concisa dos arquivos criados/alterados em `./<nome-do-repositorio>/`;
   * Evidências reais de execução (`TP-xx.x` / QA `Red → Green`, regressão, build/lint e `TP-00.3` na `ETP-00`);
   * Erros/incidentes relevantes registrados (`ERR-xx`) ou pontos anotados para a Fase 3.3 (se houver);
   * **Comandos exatos a partir de `./<nome-do-repositorio>/` e Roteiro de Validação Manual** passo a passo para o usuário testar ao vivo *(não iniciar servidor em background nem abrir processos persistentes sem o usuário pedir ou autorizar)*;
   * Pergunta direta solicitando a validação: *"Pode testar seguindo o roteiro acima e me dizer se aprova a etapa ou se encontrou algum bug/ajuste?"*.

### Fase D — Ciclo Iterativo de Feedback (`Em Ajuste`) e Triagem Rigorosa
Quando o usuário retornar da validação manual com observações, bugs ou ideias:
1. **Classificar cada apontamento explicitamente com o usuário antes de alterar código**, seguindo a governança da Seção 5 do `Docs/PLANO_IMPLANTACAO.md`:

| Tipo de Retorno do Usuário | Ação Obrigatória do Agente | Atualização no `Docs/PLANO_IMPLANTACAO.md` |
| :--- | :--- | :--- |
| **1. Bug / falha no mínimo funcional da etapa** | Mudar status da etapa para **`Em Ajuste`**, alinhar qualquer dúvida sobre o comportamento esperado, corrigir o código/testes em `./<nome-do-repositorio>/`, re-executar `TP-xx.x` + regressão + build/lint e retornar para `Aguardando Validação` (quantas iterações forem necessárias). | Seção 2 (`Em Ajuste` → `Aguardando Validação`), Seção 3 (incrementar contador de iterações), Seção 13.1 (`Ajuste`), Seção 13.2 (`ERR-xx` se relevante) e `Docs/STATUS.md`. |
| **2. Lapidação pequena não-bloqueante (`LAP-xx`)** | Confirmar com o usuário que não impede a validação do mínimo funcional e **anotar na Seção 8** sem bloquear a aprovação da etapa. | Seção 8 (`LAP-xx` com destino: Iteração Lapidação ou Fase 3.3) e menção no *Registro de Execução* da Seção 3. |
| **3. Ajuste grande / melhoria para versões futuras (`MEL-xx`)** | **Não implementar durante o MVP.** Explicar o impacto no recorte do MVP, registrar na Seção 8 e Seção 10 com portão obrigatório de **passar pelo QA primeiramente** antes de entrar em futuras versões. | Seção 8 (`MEL-xx`) + Seção 10 (Backlog Pós-MVP / Fila de QA) e menção na Seção 3. |
| **4. Mudança excepcional de escopo ou lacuna em `BRD`/`PRD`/`TRD`** | **Pausar codificação**, explicar o impacto técnico e documental, obter aprovação explícita e **sincronizar formalmente `BRD`/`PRD`/`TRD` e `PLANO_IMPLANTACAO.md`** antes de alterar o código. | Documentos de origem + Seção 3/5/13.1 (`Sincronização`) do `PLANO_IMPLANTACAO.md`. |

2. Se o retorno envolver múltiplos itens mistos (ex.: 1 bug + 1 lapidação + 1 melhoria grande), apresentar a tabela de classificação (Modelo 3) ao usuário para confirmação rápida antes de executar o ajuste.

### Fase E — Aprovação Formal, Git Isolado Transparente e Encerramento da Etapa (ou do MVP / Onda)
Somente após o usuário declarar aprovação explícita (*"Aprovada"*, *"De acordo"*, *"Pode fechar a etapa"*):

1. **Consolidar a documentação viva (fora do Git da aplicação):**
   * **`Docs/PLANO_IMPLANTACAO.md`:**
     * Seção 2: Status → **`Aprovada`**; Aprovação do Usuário → `Aprovada em YYYY-MM-DD`; *(omitir no Modelo 1B sem etapa formal)*;
     * Seção 3 (*Registro de Execução*): preencher data final, número de iterações de ajuste, evidências finais, `Aprovado por: Usuário em YYYY-MM-DD` e observações/encaminhamentos (`LAP-xx` / `MEL-xx` / `ERR-xx`);
     * Seção 13.1 (`CHANGELOG`): atualizar o status da entrada da etapa/correção para **`Aprovada`** (e registrar o hash/branch do commit caso o usuário execute ou autorize o commit);
     * Seção 13.2 (`ERR-xx`): confirmar que todos os incidentes da etapa têm causa raiz, ação e status final (`Resolvido` | `Monitorar` | `Pendente Ajuste Futuro` | `Enviado para Fase 3.3` | `Enviado para QA`).
   * **`Docs/STATUS.md`:** registrar a etapa como `Aprovada`, destacar decisões técnicas relevantes, atualizar pendências qualificadas por origem e definir o próximo passo (`ETP-XX` seguinte ou `auditoria-qa`).

2. **Protocolo de Versionamento Git Isolado (Consulta Prévia e Transparência Total):**
   Se o projeto utilizar Git (conforme Seção 5 do `Docs/PLANO_IMPLANTACAO.md` e `Docs/TRD.md`):
   * Inspecionar `git -C ./<nome-do-repositorio> status`, `git -C ./<nome-do-repositorio> branch` e `git -C ./<nome-do-repositorio> diff --stat` *(ou na raiz, somente se projeto convertido legado com estratégia não-destrutiva aprovada no TRD)* **sem fazer alterações ainda**.
   * **Apresentar obrigatoriamente ao usuário o Resumo Completo do Commit Proposto (Modelo 4)**, informando tudo antes de qualquer comando:
     * **Repositório Git Alvo:** `./<nome-do-repositorio>/` *(ou raiz legado com artefatos SDD ignorados conforme TRD)*;
     * **Branch atual** e, se a estratégia for *branch por etapa*, **branch de destino e plano de merge**;
     * **Verificação de isolamento e segurança:** confirmar explicitamente que **nenhum `.env`, credencial, arquivo temporário nem artefato de governança SDD (`Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`)** está incluído no commit;
     * **Lista completa de arquivos do código/testes** que serão incluídos no commit (criados, modificados e removidos), observando separadamente que `Docs/PLANO_IMPLANTACAO.md` e `Docs/STATUS.md` já foram atualizados localmente fora do repositório Git da aplicação;
     * **Mensagem de commit completa** (título padronizado, ex.: `feat(ETP-01): ...` ou `fix(QA): ...` + corpo listando entregas, testes `TP-xx.x` / QA validados e eventuais referências de `ERR-xx`);
     * **Comandos Git exatos** que seriam executados dentro de `./<nome-do-repositorio>/` (ex.: `git -C ./<nome-do-repositorio> add ...`, `git -C ./<nome-do-repositorio> commit -m ...`).
   * **Perguntar explicitamente ao usuário:** deseja que eu execute o commit local agora, prefere ajustar a mensagem/arquivos ou prefere fazer o commit manualmente?
   * **Regra de segurança:** nunca executar `git push`, `git reset --hard`, `git rebase -i`, `git checkout -- .` ou qualquer comando destrutivo sem autorização expressa. Caso o commit seja executado, atualizar a coluna `Commit / Branch` na Seção 13.1 do `Docs/PLANO_IMPLANTACAO.md`.

3. **Encaminhamento após Aprovação (Arquitetura de Chats Separados + Torre de Controle):**
   * **Se ainda houver etapas `Pendente` (`ETP-XX`):** orientar o usuário a executar **`/encerrar`** neste chat e abrir um **chat novo e limpo** acionando diretamente **`/executar-etapa`** para a próxima etapa *(lembrando que `/retomar` é usado apenas ao continuar a **mesma etapa** em outro chat e que o chat fixo `/init-projeto` atua como Torre de Controle para acompanhar o progresso geral)*.
   * **Se concluiu correções pontuais pós-auditoria (Modelo 1B) ou etapas formais de remediação pós-auditoria:** atualizar `Docs/STATUS.md` com os testes `Red` do QA zerados (`Green`) e próximo passo **`/auditoria-qa` *(Modo Re-auditoria)***, recomendando `/encerrar` e abertura de um **chat novo e limpo** acionando diretamente `/auditoria-qa`.
   * **Se esta foi a última etapa do MVP (`ETP-NN`) ou de uma onda `v2+`:**
     1. Revisar com o usuário todos os itens do **Marco de Encerramento do MVP (Seção 9)** do `Docs/PLANO_IMPLANTACAO.md` (ou critérios de fechamento da onda `v2+`):
        * Todas as etapas previstas (`ETP-00`..`ETP-NN`) estão `Aprovada` ou `Baseline (Já Implementado)`;
        * Suite completa de regressão (`TP-xx.x` de todas as etapas + testes permanentes de auditoria) + build/lint passando 100% em `./<nome-do-repositorio>/`;
        * Todos os fluxos ponta a ponta do escopo (`MVP (Essencial)` ou onda `v2+`) validados pelo usuário em execução real;
        * Seção 8 revisada (`LAP-xx` encaminhados para lapidação/Fase 3.3 e `MEL-xx` grandes confirmados na fila de **QA para versões futuras**);
        * Seção 13 (`CHANGELOG` e `ERR-xx`) atualizada e eventuais erros marcados para ajuste futuro encaminhados para a Fase 3.3 ou fila de QA.
     2. Após confirmação do usuário, alterar o cabeçalho de `Docs/PLANO_IMPLANTACAO.md` para **`Status: MVP Concluído`** *(ou registrar conclusão da onda `v2+`)* e atualizar `Docs/STATUS.md` apontando para a **Fase 3.3 (`/auditoria-qa`)**.
     3. Recomendar `/encerrar` e abertura de um **chat novo e limpo** acionando diretamente `/auditoria-qa` *(ou consultar o chat fixo `/init-projeto` como Torre de Controle)*.

---

## 4. Integração com a Seção 13 do `Docs/PLANO_IMPLANTACAO.md` (CHANGELOG e Erros `ERR-xx`)

Para garantir rastreabilidade técnica contínua durante toda a implantação sem criar arquivos redundantes, a skill `executar-etapa` mantém viva a **Seção 13** do `Docs/PLANO_IMPLANTACAO.md`:

### 4.1. Subseção `13.1. CHANGELOG da Implantação`
Registra cronologicamente cada entrega relevante por etapa ou iteração de ajuste:
* **Colunas:** `Data` | `Etapa / Iteração` | `Tipo (Fundação / Entrega / Ajuste / Sincronização)` | `Resumo das Alterações (Arquivos / Entregas)` | `Commit / Branch` | `Status`
* **Regra:** toda etapa aprovada (e toda rodada de correção pós-auditoria) deve ter ao menos uma linha consolidada; rodadas relevantes de `Em Ajuste` ou sincronizações documentais também entram para preservar a linha do tempo real.

### 4.2. Subseção `13.2. Registro de Erros e Incidentes durante a Implantação (ERR-xx)`
Registra erros técnicos, de ambiente, de integração, regressões ou bugs relevantes descobertos durante a Fase 3.2 para apoiar manutenção, Fase 3.3 e futuros ajustes:
* **Colunas:** `ID` | `Etapa / Data` | `Descrição do Erro / Sintoma` | `Causa Raiz` | `Ação / Correção Aplicada` | `Impacto / Ajuste Futuro (Nenhum / Fase 3.3 / QA / Próxima Etapa)` | `Status`
* **Valores de Status:** `Resolvido` | `Monitorar` | `Pendente Ajuste Futuro` | `Enviado para Fase 3.3` | `Enviado para QA`.
* **Quando registrar:** sempre que um erro exigir investigação real, ultrapassar ajuste trivial de digitação, envolver incompatibilidade de biblioteca/ambiente, quebrar regressão, motivar uma rodada de `Em Ajuste` ou correção pós-auditoria, ou exigir acompanhamento em etapas futuras/Fase 3.3.

---

## 5. Adaptação por Perfil (Enxuto vs. Completo)

A disciplina central (bloqueio rígido, isolamento `./<nome-do-repositorio>/`, proteção de `Baseline` quando *brownfield*, Micro-Plano validado antes do código, testes + regressão + blindagem de testes do QA, validação manual, registro de progresso + Seção 13 e Git isolado transparente) **é obrigatória em ambos os perfis**. A diferença está apenas no nível de concisão:

| Aspecto | Perfil Enxuto | Perfil Completo |
| :--- | :--- | :--- |
| **Micro-Plano e Relatório de Entrega** | Objetivo e direto (pasta `./<nome-do-repositorio>/`, lista de arquivos, IDs, `TP-xx.x` e roteiro manual) | Detalhado com rastreabilidade explícita a `ADR-xx`, `DIR-xx`, `RSK-xx`, `CA-xx.x` BDD e impactos cruzados |
| **Registro de Execução e Seção 13 (`CHANGELOG` / `ERR-xx`)** | Obrigatório e enxuto (foco em arquivos-chave, evidência de testes e erros relevantes) | Obrigatório e completo (inclui comandos exatos, detalhes de migração/seed, cobertura de `CA-xx.x` e análise de causa raiz em `ERR-xx`) |
| **Triagem `LAP-xx` / `MEL-xx` (QA) e Git Isolado Transparente** | Obrigatório | Obrigatório |

---

## 6. Critérios de Qualidade da Skill (`Template/.agents/skills/executar-etapa/`)

Antes de considerar a skill pronta dentro de `Template/`:
- [ ] `Template/.agents/skills/executar-etapa/SKILL.md` possui *frontmatter* YAML com `name: executar-etapa` e `description:` em linha única (reconhecimento nativo no menu `/`).
- [ ] O `SKILL.md` permanece enxuto (divulgação progressiva), delegando os modelos detalhados de interação (Micro-Plano, Micro-Plano Pós-Auditoria, Relatório de Entrega, Triagem e Proposta Transparente de Commit Git Isolado) para `resources/modelos_interacao_etapa.md`.
- [ ] Todo o conteúdo dentro de `Template/.agents/skills/executar-etapa/` é **100% genérico** (zero referências a `Documentos/` ou a este repositório).
- [ ] A skill implementa fielmente o contrato completo de `Docs/PLANO_IMPLANTACAO.md` (incluindo pasta/Git isolado `./<nome-do-repositorio>/` e `TP-00.3`, suporte *brownfield* com `Baseline (Já Implementado)` e `Módulos Ignorados`, blindagem dos testes `Red` do `/auditoria-qa`, etapas de remediação/ondas `v2+`, chats separados e Seção 13).
- [ ] O Modelo 4 (Commit Git) jamais inclui `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md` ou `CLAUDE.md` no commit da aplicação.
- [ ] As diretrizes de segurança de skills são integralmente respeitadas (sem envio de segredos, sem comandos destrutivos sem autorização, respeito rígido às fronteiras do SDD).
