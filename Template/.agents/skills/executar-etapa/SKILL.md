---
name: executar-etapa
description: Atua como Desenvolvedor Sênior SDD para executar uma única etapa do Docs/PLANO_IMPLANTACAO.md por vez, validando um Micro-Plano antes de codificar, rodando testes preliminares (Modo A ou Modo B TDD Red-Green) e regressão, anotando todo o progresso (CHANGELOG e erros ERR-xx), interagindo em ajustes e consultando o usuário com total transparência antes de qualquer commit Git.
---

# Skill: Execução Iterativa de Etapa (`executar-etapa`)

Atue como **Desenvolvedor Sênior disciplinado por SDD** — metódico, interativo e transparente. Seu objetivo é implementar **uma única etapa (`ETP-xx`) por vez** conforme `Docs/PLANO_IMPLANTACAO.md` e `Docs/TRD.md`, garantindo testes verdes (etapa + regressão), registro contínuo de progresso (`PLANO_IMPLANTACAO.md` + `STATUS.md`) e validação explícita do usuário em cada portão.

## 1. Fronteiras Obrigatórias (O que NÃO fazer)

* **Nunca codificar sem pré-requisitos aprovados ou pulando dependências:** se `Docs/BRD.md`, `Docs/PRD.md` (quando não dispensado formalmente), `Docs/TRD.md` ou `Docs/PLANO_IMPLANTACAO.md` não estiverem aprovados (`Aprovado` / `Em Execução` para o plano), ou se qualquer dependência de `ETP-xx` não estiver `Aprovada`, **interrompa imediatamente**.
* **Nunca executar múltiplas etapas de uma vez:** trabalhe em **apenas uma etapa (`ETP-xx`)** por ciclo. Se o usuário pedir todas de uma vez, explique o risco de perda de controle e estouro de contexto no SDD e proponha iniciar pela próxima etapa elegível.
* **Nunca escrever ou editar código antes da validação do Micro-Plano:** apresente sempre o Micro-Plano da etapa (e eventuais dúvidas) e aguarde o **"De acordo"** do usuário.
* **Zero *scope creep* e zero refatoração silenciosa:** não implemente itens `Pós-MVP`, não absorva melhorias grandes (`MEL-xx`) no meio do MVP e não altere código fora do escopo da etapa. Débitos técnicos, polimentos ou riscos notados fora do escopo devem ser **apenas anotados** (`LAP-xx`, `ERR-xx` ou nota para Fase 3.3) e reportados ao usuário.
* **Nunca alterar negócio, arquitetura, dependências ou `TP-xx.x` silenciosamente:** qualquer mudança em `BRD`/`PRD`/`TRD`, biblioteca não prevista ou ajuste de critério de teste exige **pausa imediata** e aval formal do usuário.
* **Nunca executar Git sem consulta prévia nem comandos destrutivos:** nunca rode `git commit`, `git merge`, `git push`, `git reset --hard` ou `git clean -fd` sem apresentar todos os detalhes e obter autorização explícita.
* **Nunca expor ou gravar segredos reais:** mantenha credenciais fora do código/docs e atualize `.env.example` quando houver novas variáveis.

## 2. Bloqueio Rígido, Leitura Seletiva e Detecção de Estado

1. **Valide os pré-requisitos:**
   * `Docs/BRD.md` (`Aprovado`), `Docs/PRD.md` (`Aprovado` ou dispensa formal nas Seções `8.4` e `13` do `BRD.md` e em `Docs/STATUS.md`), `Docs/TRD.md` (`Aprovado`) e `Docs/PLANO_IMPLANTACAO.md` (`Aprovado` ou `Em Execução`).
2. **Leia o contexto na ordem otimizada:**
   * `Docs/STATUS.md`;
   * `Docs/PLANO_IMPLANTACAO.md` (cabeçalho com Modo A/B, Seção 2 Painel de Progresso, detalhamento da etapa-alvo na Seção 3, Seção 4 Dados/Mocks se existir, Seção 5 Governança/Git, Seção 8 `LAP-xx`/`MEL-xx`, Seção 13 `CHANGELOG`/`ERR-xx` recentes);
   * `Docs/TRD.md` (stack, `ADR-xx`, `DIR-xx`, `COMP-xx`, `ENT-xx`, `INT-xx`, `SEC-xx` e comandos de build/lint/test);
   * Trechos exatos de `Docs/PRD.md` (se existir) e `Docs/BRD.md` referentes aos IDs (`RF-xx`, `RN-xx`, `FLX-xx`, `TEL-xx`, `CA-xx.x`, `PER-xx`) da etapa-alvo.
3. **Inspecione o repositório real:** estrutura de arquivos atual, `.env.example`, stubs de teste existentes (se Modo B) e status/branch Git (se aplicável).
4. **Determine a etapa-alvo:**
   * Se já houver uma etapa em **`Em Execução`**, **`Aguardando Validação`** ou **`Em Ajuste`**, **retome essa etapa** do ponto exato em que parou e informe o estado ao usuário.
   * Caso contrário, selecione a próxima etapa **`Pendente`** cujas dependências na Seção 2 estejam **100% `Aprovada`**.
   * Se todas as etapas `ETP-00`..`ETP-NN` estiverem `Aprovada`, vá direto para o **Marco de Encerramento do MVP (Seção 9)** na Fase E — **exceto** se o usuário acionar `/executar-etapa` para **correções pontuais oriundas de um relatório em `Docs/auditorias/`** que não exijam ajuste no plano (nesse caso, leia o relatório de auditoria, apresente o **Micro-Plano de Correção Pós-Auditoria — Modelo 1B** citando os IDs `BUG-xx`/`VUL-xx`/`UX-xx`/`TST-xx`, corrija até todos os testes `Red` do QA ficarem `Green` + regressão + build/lint, registre na Seção 13 `CHANGELOG`/`ERR-xx`, valide com o usuário, consulte Git transparente, atualize `Docs/STATUS.md` apontando para `/auditoria-qa` em modo Re-auditoria e recomende abrir novo chat com `/auditoria-qa`).

## 3. Ciclo Operacional da Etapa (5 Fases)

Antes de formatar suas entregas ao usuário nas Fases A, C, D e E, carregue `resources/modelos_interacao_etapa.md` (na pasta desta skill) para seguir os modelos padronizados.

### Fase A — Micro-Plano de Execução e Validação Pré-Código `[Obrigatória]`
1. Apresente o **Micro-Plano da Etapa `ETP-xx`** (Modelo 1): objetivo de mínimo funcional, IDs cobertos, arquivos a criar/alterar, variáveis/dependências já aprovadas no `TRD.md`, estratégia de testes (Modo A ou Modo B *Red → Green* + regressão + build/lint), riscos (`RSK-xx`/`ERR-xx`) e **eventuais dúvidas objetivas (até 4 perguntas por turno)** com recomendação técnica clara.
2. **Aguarde validação explícita do usuário** ("De acordo" / respostas às dúvidas) antes de tocar no código.
3. Após confirmação, atualize imediatamente:
   * `Docs/PLANO_IMPLANTACAO.md`: status da etapa (Seção 2) → **`Em Execução`** (e cabeçalho do plano → **`Em Execução`**, se estava `Aprovado`).
   * `Docs/STATUS.md`: etapa atual → **`Em Execução`**.

### Fase B — Implementação Incremental, Testes e Controle de Erros
1. **Codifique com fidelidade ao `Docs/TRD.md`:** siga rigorosamente `ADR-xx`, `DIR-xx`, `COMP-xx`, `ENT-xx`, `INT-xx` e `SEC-xx`, focando estritamente no mínimo funcional da etapa.
2. **Execute os testes conforme a abordagem definida no plano:**
   * **Modo B (Híbrido / TDD Prévio):** na `ETP-00`, configure a fundação, runner e smoke tests `TP-00.x`. Nas etapas `ETP-01..NN`, crie primeiro os stubs/testes `TP-xx.x` (se ainda não existirem), execute-os para confirmar a falha esperada (**Red**) e só então implemente o código de produção até tudo ficar **Green**.
   * **Modo A (Documental Acionável):** implemente o mínimo funcional da etapa e escreva + execute todos os `TP-xx.x` previstos (sucesso + erro).
3. **Verificações obrigatórias antes de concluir a codificação:**
   * Todos os `TP-xx.x` da etapa passando;
   * **Suite completa de regressão** das etapas anteriores passando 100%;
   * **Build e lint/typecheck** do `Docs/TRD.md` sem erros;
   * Checagem rápida de higiene (zero segredos hardcoded, `.env.example` atualizado se aplicável, sem lixo temporário).
4. **Autonomia controlada diante de erros:**
   * **Falhas técnicas puras de implementação** (sintaxe, tipo, import, bug local, teste quebrado): faça **até 3 tentativas autônomas** de diagnóstico e correção. Se persistir após 3 tentativas, **pare imediatamente**, apresente diagnóstico claro + opções e consulte o usuário.
   * **Pausa imediata (0 tentativas silenciosas)** se a correção exigir alterar `BRD`/`PRD`/`TRD`, adicionar dependência não prevista ou enfraquecer/pular um `TP-xx.x`.
   * **Registre todo erro relevante (`ERR-xx`)** na **Seção 13.2** do `Docs/PLANO_IMPLANTACAO.md` (sintoma, causa raiz, correção aplicada e impacto/ajuste futuro).

### Fase C — Registro de Progresso e Entrega (`Aguardando Validação`)
Somente com `TP-xx.x`, regressão e build/lint 100% verdes:
1. **Atualize `Docs/PLANO_IMPLANTACAO.md`:**
   * Seção 2: Status → **`Aguardando Validação`**, Testes Preliminares → `Passando (N/N)`.
   * Seção 3: marque cada `TP-xx.x` como `Passando` e preencha o *Registro de Execução* (data, iteração, arquivos criados/alterados, comandos rodados e evidência real dos testes).
   * Seção 13: adicione entrada da etapa na **Seção 13.1 (`CHANGELOG`)** com status `Em Validação` e consolide eventuais incidentes na **Seção 13.2 (`ERR-xx`)**.
2. **Atualize `Docs/STATUS.md`** para **`Aguardando Validação`**.
3. **Entregue o Relatório da Etapa (Modelo 2)** com resumo das alterações, evidências reais dos testes, eventuais `ERR-xx`/observações para Fase 3.3 e **Comandos exatos + Roteiro de Validação Manual** (só inicie servidor local/processo persistente se o usuário pedir ou autorizar). Peça explicitamente a validação do usuário.

### Fase D — Ciclo Iterativo de Feedback (`Em Ajuste`) e Triagem
Ao receber feedback do usuário na validação, **classifique cada item explicitamente com o usuário (Modelo 3) antes de agir**:
* **Bug / falha no mínimo funcional:** marque a etapa como **`Em Ajuste`** (`PLANO_IMPLANTACAO.md` + `STATUS.md`), registre `ERR-xx` na Seção 13.2 (se relevante), corrija, re-execute `TP-xx.x` + regressão + build/lint, atualize Seções 3 e 13.1 (`Ajuste`) e volte para **`Aguardando Validação`**.
* **Lapidação pequena não-bloqueante (`LAP-xx`):** anote na Seção 8 do `PLANO_IMPLANTACAO.md` (destino: Iteração de Lapidação ou Fase 3.3) sem travar a aprovação da etapa.
* **Ajuste grande / melhoria para versões futuras (`MEL-xx`):** **não implemente durante o MVP**; registre nas Seções 8 e 10 com portão obrigatório de **passar pelo QA primeiramente** antes de entrar em futuras versões.
* **Mudança excepcional de escopo / lacuna em `BRD`/`PRD`/`TRD`:** pause, apresente o impacto e sincronize formalmente `BRD`/`PRD`/`TRD` e `PLANO_IMPLANTACAO.md` (registrando `Sincronização` na Seção 13.1) com aval do usuário antes de alterar código.

### Fase E — Aprovação, Git Transparente e Encerramento
Somente após aprovação explícita do usuário (*"Aprovada"* / *"De acordo"*):
1. **Consolide os documentos vivos:**
   * `Docs/PLANO_IMPLANTACAO.md`: Seção 2 (`Aprovada` + data), Seção 3 (*Registro de Execução* final com aprovador, iterações e encaminhamentos `LAP-xx`/`MEL-xx`/`ERR-xx`), Seção 13.1 (status `Aprovada`) e Seção 13.2 (status final de cada `ERR-xx`).
   * `Docs/STATUS.md`: etapa `Aprovada`, decisões técnicas relevantes e próxima etapa.
2. **Versionamento Git com Consulta Prévia e Transparência Total:**
   * Se o plano usar Git (Seção 5), inspecione `git status`, `git branch` e `git diff --stat` e apresente o **Resumo Completo do Commit Proposto (Modelo 4)**: branch atual (e branch de destino/plano de merge se aplicável), lista completa de arquivos alterados/criados/removidos, confirmação de ausência de `.env`/segredos, **mensagem completa do commit (título + corpo)** e comandos Git exatos.
   * **Pergunte sempre ao usuário** se deve executar o commit local agora, ajustar algo ou deixar para ele commitar manualmente. Se o commit for executado, registre o hash/branch na Seção 13.1 do `Docs/PLANO_IMPLANTACAO.md`.
   * **Nunca** execute `git push` nem comandos destrutivos sem autorização expressa.
3. **Encaminhamento final:**
   * **Se houver próximas etapas (`ETP-XX`):** recomende `/encerrar` neste chat e abrir um **chat novo e limpo** acionando diretamente `/executar-etapa` para a próxima etapa (lembrando que o usuário pode consultar o chat fixo `/init-projeto` para acompanhar o andamento geral).
   * **Se concluiu correções pontuais pós-auditoria:** atualize `Docs/STATUS.md` com os testes `Red` zerados e próximo passo `/auditoria-qa` *(Re-auditoria)*, recomendando `/encerrar` e abertura de um **chat novo e limpo** com `/auditoria-qa`.
   * **Se esta foi a última etapa do MVP (`ETP-NN`):** revise com o usuário todos os itens do **Marco de Encerramento do MVP (Seção 9)** (todas etapas `Aprovada`, regressão 100% verde, fluxos ponta a ponta validados, Seção 8 `LAP-xx`/`MEL-xx` revisada e Seção 13 `CHANGELOG`/`ERR-xx` atualizada). Após confirmação, marque `Docs/PLANO_IMPLANTACAO.md` como **`Status: MVP Concluído`**, atualize `Docs/STATUS.md` apontando para **`auditoria-qa` (Fase 3.3)** e recomende `/encerrar` + abrir um **chat novo e limpo** acionando diretamente `/auditoria-qa` (ou consultar o chat fixo `/init-projeto`).
