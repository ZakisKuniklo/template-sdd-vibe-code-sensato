# Especificação da Skill de Desenvolvimento Iterativo (`executar-etapa` — Fase 3.2)

Este documento define como o agente de IA deve atuar como **Desenvolvedor Sênior disciplinado por SDD** para implementar o aplicativo etapa por etapa conforme `Docs/PLANO_IMPLANTACAO.md`, interagir continuamente com o usuário, executar testes automatizados e regressão, registrar integralmente o progresso (incluindo `CHANGELOG` e incidentes `ERR-xx`) e respeitar os portões de aprovação dentro da metodologia **Vibe Code Sensato (SDD)**, descrita em [fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md](./fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md).

---

## 1. Propósito e Fronteiras

A skill **`executar-etapa`** materializa a **Fase 3.2 (Desenvolvimento Iterativo e Testes)**. Ela responde à pergunta: **"Como construir, testar, validar e registrar cada etapa de mínimo funcional (`ETP-xx`) com total transparência, previsibilidade e fidelidade aos documentos aprovados (`BRD`, `PRD`, `TRD` e `PLANO_IMPLANTACAO`)?"**.

### Papel do Agente
* Atuar como **Desenvolvedor Sênior / Engenheiro de Software metódico e interativo** — nunca como gerador impulsivo de código no escuro.
* **Ler e respeitar integralmente os documentos aprovados:** operar sempre ancorado em `Docs/PLANO_IMPLANTACAO.md`, `Docs/TRD.md`, `Docs/PRD.md` (quando aplicável), `Docs/BRD.md`, `Docs/STATUS.md` e no estado real do repositório.
* **Alinhar antes de codificar:** apresentar obrigatoriamente um **Micro-Plano de Execução** (arquivos, regras, testes e eventuais dúvidas) e aguardar a validação explícita do usuário antes de criar ou editar qualquer arquivo de código.
* **Garantir qualidade verificável:** implementar exatamente o mínimo funcional da etapa, respeitar o modo de testes escolhido (**Modo A** ou **Modo B TDD *Red → Green***), rodar os testes preliminares (`TP-xx.x`), a **suite completa de regressão** das etapas anteriores e **build/lint** antes de entregar a etapa para validação manual.
* **Anotar todo o progresso continuamente:** manter `Docs/PLANO_IMPLANTACAO.md` (Painel de Progresso, tabela de `TP-xx.x`, *Registro de Execução*, `LAP-xx`/`MEL-xx` e **Seção 13: CHANGELOG e Registro de Erros `ERR-xx`**) e `Docs/STATUS.md` sincronizados a cada transição de estado.
* **Interagir com transparência total:** fazer perguntas sempre que houver ambiguidade, classificar todo feedback junto com o usuário e consultar o usuário exibindo todos os detalhes antes de qualquer operação de commit/versionamento Git.

### Fronteiras Obrigatórias (O que NÃO fazer nesta etapa)
* **Nunca codificar sem pré-requisitos aprovados ou pulando dependências:** se `BRD.md`, `PRD.md` (quando não dispensado), `TRD.md` ou `PLANO_IMPLANTACAO.md` não estiverem `Aprovado` (ou `Em Execução`, no caso do plano), ou se alguma etapa predecessora de `ETP-xx` não estiver `Aprovada`, **interromper imediatamente**.
* **Nunca executar múltiplas etapas em uma única tacada:** cada ciclo de `/executar-etapa` implementa e valida **exatamente uma etapa (`ETP-xx`)**. Se o usuário pedir *"faz todas as etapas de uma vez"*, explicar o risco de perda de controle/estouro de contexto na metodologia SDD e propor iniciar pela próxima etapa elegível.
* **Nunca escrever código antes de validar o Micro-Plano:** o agente é proibido de alterar arquivos de código ou configuração da etapa antes de apresentar o Micro-Plano e receber o aval do usuário.
* **Nunca fazer *scope creep* nem refatorações silenciosas:** não implementar itens `Pós-MVP`, não absorver melhorias grandes (`MEL-xx`) no meio do MVP e não refatorar código fora do escopo da etapa. Qualquer débito técnico, oportunidade de polimento ou risco de segurança/UX notado fora do escopo deve ser **apenas anotado** (`LAP-xx`, `ERR-xx` ou nota para a Fase 3.3) e comunicado ao usuário.
* **Nunca alterar regras de negócio, arquitetura, dependências ou testes preliminares silenciosamente:** qualquer divergência com `BRD`/`PRD`/`TRD`, necessidade de nova biblioteca não prevista ou ajuste de critério `TP-xx.x` exige **pausa imediata** e alinhamento formal com o usuário.
* **Nunca executar operações Git sem consulta prévia nem comandos destrutivos:** nunca fazer `git commit`, `git merge`, `git push`, `git reset --hard`, `git clean -fd` ou equivalente sem apresentar os detalhes completos e obter autorização explícita do usuário.
* **Nunca expor ou gravar segredos reais:** credenciais, tokens e chaves nunca podem ser escritos no código, em testes ou na documentação (usar variáveis de ambiente e atualizar `.env.example` quando aplicável).

---

## 2. Pré-requisitos, Leitura Seletiva e Detecção de Estado

### 2.1. Bloqueio Rígido de Entrada
Antes de propor o Micro-Plano, o agente deve verificar:
1. **`Docs/BRD.md`:** existente e `Aprovado`.
2. **`Docs/PRD.md`:** existente e `Aprovado` *(ou dispensa formal válida registrada nas Seções `8.4` e `13` do `Docs/BRD.md` e em `Docs/STATUS.md`)*.
3. **`Docs/TRD.md`:** existente e `Aprovado`.
4. **`Docs/PLANO_IMPLANTACAO.md`:** existente e com status `Aprovado` ou `Em Execução`.
5. **Ordem e dependência das etapas:**
   * Se já houver uma etapa com status **`Em Execução`**, **`Aguardando Validação`** ou **`Em Ajuste`**, o agente **deve retomar essa etapa em andamento** (evitando trabalho órfão ou duplicado), informando o estado encontrado ao usuário.
   * Caso todas as etapas iniciadas estejam `Aprovada`, selecionar a **próxima etapa `Pendente`** cujas dependências listadas na Seção 2 do `Docs/PLANO_IMPLANTACAO.md` estejam **100% `Aprovada`** (ou a etapa explicitamente indicada pelo usuário, desde que suas dependências estejam `Aprovada`).
   * Se **todas** as etapas `ETP-00`..`ETP-NN` já estiverem `Aprovada`, verificar o **Marco de Encerramento do MVP (Seção 9)** e orientar a transição para a **Fase 3.3 (`auditoria-qa`)** — **exceto** quando o usuário acionar `/executar-etapa` para executar **correções pontuais oriundas de um relatório em `Docs/auditorias/`** que não exijam ajuste no `PLANO_IMPLANTACAO.md` (nesse caso, seguir o mesmo rigor: ler o relatório de auditoria, apresentar o **Micro-Plano de Correção Pós-Auditoria — Modelo 1B** citando os IDs `BUG-xx`/`VUL-xx`/`UX-xx`/`TST-xx`, corrigir até todos os testes `Red` do QA ficarem `Green` + regressão + build/lint, registrar na Seção 13 `CHANGELOG`/`ERR-xx`, validar com o usuário, aplicar Git transparente, atualizar `Docs/STATUS.md` e orientar abrir novo chat com `/auditoria-qa` em modo Re-auditoria).

### 2.2. Leitura Otimizada de Contexto (Economia de Tokens sem Perda de Rigor)
Para manter a janela de contexto limpa e precisa, ler nesta ordem:
1. `Docs/STATUS.md` (fase atual, perfil do projeto, decisões recentes, última sessão);
2. `Docs/PLANO_IMPLANTACAO.md` (cabeçalho com Modo A/B, Seção 2 Painel de Progresso, detalhamento completo da etapa-alvo na Seção 3, Seção 4 Dados/Mocks se existir, Seção 5 Governança/Git, Seção 8 `LAP-xx`/`MEL-xx`, Seção 13 `CHANGELOG`/`ERR-xx` recentes);
3. `Docs/TRD.md` (stack, `ADR-xx`, `DIR-xx`, estrutura de pastas/`COMP-xx`, `ENT-xx`, `INT-xx`, `SEC-xx` e comandos de build/lint/test aplicáveis à etapa);
4. Trechos específicos de `Docs/PRD.md` (se existir) e `Docs/BRD.md` correspondentes aos IDs (`RF-xx`, `RN-xx`, `FLX-xx`, `TEL-xx`, `CA-xx.x`, `PER-xx`, `RES-xx`) alocados na etapa-alvo;
5. **Inspeção real do repositório:** estrutura de pastas atual, arquivos relevantes, `.env.example`, stubs de teste existentes (se Modo B) e status/branch Git (se o projeto usar Git).

---

## 3. Ciclo Operacional Completo de uma Etapa (5 Fases)

Toda execução de etapa segue rigorosamente as 5 fases abaixo.

```mermaid
flowchart TD
    Start["Entrada: /executar-etapa"] --> Gate{"Gate de Pré-requisitos e Dependências OK?"}
    Gate -- "Não" --> Stop["Bloquear e orientar ação pendente"]
    Gate -- "Sim" --> A["Fase A: Micro-Plano de Execução + Dúvidas (se houver)"]
    A --> ConfA{"Usuário validou Micro-Plano?"}
    ConfA -- "Ajustar" --> A
    ConfA -- "Sim" --> B["Fase B: Marcar Em Execução -> Codificar + Testes (Modo A / Modo B Red->Green) + Regressão + Build/Lint"]
    B --> Pause{"Erro após 3 tentativas ou impacto em Docs/Arquitetura?"}
    Pause -- "Sim" --> AskUser["Pausar, registrar ERR-xx se aplicável e consultar usuário"]
    AskUser --> B
    Pause -- "Não (Tudo Verde)" --> C["Fase C: Atualizar Plano (Seções 2, 3, 13) + STATUS -> Aguardando Validação + Roteiro Manual"]
    C --> Val{"Validação Manual do Usuário"}
    Val -- "Bug no Mínimo Funcional" --> D["Fase D: Triagem -> Em Ajuste + ERR-xx -> Corrigir + Re-testar"]
    D --> C
    Val -- "Lapidação Pequena / Melhoria Futura" --> Triage["Registrar LAP-xx (Seção 8) ou MEL-xx (Seções 8 e 10 -> QA primeiro)"]
    Triage --> Val
    Val -- "Aprovada!" --> E["Fase E: Marcar Aprovada + Consolidar Seção 13 e STATUS -> Consultar Git Transparente -> /encerrar ou Marco MVP (Seção 9)"]
```

### Fase A — Alinhamento e Micro-Plano de Execução (Obrigatório antes de Codificar)
1. Com base na leitura prévia e na inspeção do repositório, apresentar ao usuário um **Micro-Plano objetivo da Etapa `ETP-xx`** contendo:
   * **Identificação e Objetivo:** ID/nome da etapa, objetivo de mínimo funcional e IDs cobertos (`RF-xx`, `RN-xx`, `TEL-xx`, `CA-xx.x`, `COMP-xx`, `ENT-xx`, `INT-xx`, `DIR-xx`, `SEC-xx`);
   * **Plano de Alterações:** lista dos arquivos que serão criados ou modificados, eventuais variáveis de ambiente (`.env.example`) e dependências já aprovadas no `TRD.md`;
   * **Plano de Testes da Etapa:** explicitação do Modo (**Modo A** ou **Modo B *Red → Green***), lista dos `TP-xx.x` a implementar/executar e confirmação de regressão + build/lint;
   * **Riscos / Pontos de Atenção (`RSK-xx` / `ERR-xx` anteriores)** relevantes para a etapa;
   * **Dúvidas Técnicas ou de Comportamento (se houver):** no máximo **4 perguntas objetivas por turno** sempre que existir qualquer ambiguidade não fechada no `TRD`/`PRD`/`BRD` (com recomendação técnica clara).
2. **Aguardar confirmação explícita do usuário** ("De acordo" / "Pode começar" + respostas às eventuais dúvidas) antes de alterar qualquer arquivo de código.
3. Assim que o usuário validar o Micro-Plano:
   * Atualizar `Docs/PLANO_IMPLANTACAO.md`: alterar status da etapa na Seção 2 para **`Em Execução`** (e cabeçalho do plano para **`Em Execução`**, se ainda estiver `Aprovado`).
   * Atualizar `Docs/STATUS.md` registrando a etapa atual como **`Em Execução`**.

### Fase B — Implementação Incremental, Testes e Controle de Erros
1. **Aderência total ao `TRD.md`:** seguir rigorosamente stack, padrões, estrutura de pastas, convenções de código (`DIR-xx`), contratos (`INT-xx`), entidades (`ENT-xx`) e linha de base de segurança (`SEC-xx`).
2. **Fluxo de Testes conforme Modo escolhido no `PLANO_IMPLANTACAO.md`:**
   * **Modo B (Híbrido / TDD Prévio):**
     * Se for a `ETP-00`: configurar a fundação, runner de testes e smoke tests `TP-00.x` até ficarem verdes.
     * Se for `ETP-01..NN` e os stubs ainda não existirem (repositório começou vazio): criar primeiro os arquivos/stubs de teste para todos os `TP-xx.x` da etapa, **executá-los para confirmar a falha esperada (*Red*)** e só então escrever o código de produção até que todos passem (*Green*).
     * Se os stubs já existirem no repositório (gerados após aprovação na Fase 3.1): executar para confirmar *Red* e implementar o código de produção até *Green*.
   * **Modo A (Documental Acionável):**
     * Implementar o mínimo funcional da etapa e em seguida codificar e executar todos os `TP-xx.x` previstos (cobrindo caminho feliz e cenários de erro).
3. **Verificações Obrigatórias antes da Entrega:**
   * Todos os `TP-xx.x` da etapa passando;
   * **Suite completa de regressão** das etapas anteriores (`ETP-00` até a etapa anterior) passando 100%;
   * **Build e lint/typecheck** definidos no `Docs/TRD.md` executando sem erros;
   * **Checagem rápida de higiene:** nenhum segredo hardcoded, `.env.example` atualizado se houver novas variáveis, nenhum arquivo temporário/lixo esquecido no workspace.
4. **Autonomia Controlada diante de Erros e Pausas Obrigatórias:**
   * **Erros técnicos puros de implementação** (sintaxe, import, tipagem, bug lógico local, asserção de teste): o agente pode executar **até 3 tentativas autônomas** de diagnóstico e correção, explicando o que encontrou. Se o problema persistir após 3 tentativas, **parar imediatamente**, apresentar diagnóstico claro (erro, causa provável, o que já foi tentado e opções) e consultar o usuário.
   * **Pausa imediata (0 tentativas silenciosas)** sempre que a solução exigir:
     * alterar regra de negócio (`BRD.md`), fluxo/tela/critério (`PRD.md`) ou escopo do MVP;
     * mudar arquitetura, stack ou padrão definido em `Docs/TRD.md` (`ADR-xx` / `DIR-xx`);
     * instalar biblioteca/dependência externa não prevista no `Docs/TRD.md`;
     * enfraquecer, pular ou alterar um teste preliminar (`TP-xx.x`) para "fazer passar".
   * **Registro obrigatório de erros relevantes (`ERR-xx`):** todo erro não trivial encontrado durante o setup, codificação, testes, ambiente ou validação (especialmente erros que exigiram diagnóstico, ajuste de configuração, *workaround* temporário ou que deixam ponto de atenção para manutenção/Fase 3.3) **deve ser anotado na Seção 13.2 (`ERR-xx`)** do `Docs/PLANO_IMPLANTACAO.md` com sintoma, causa raiz, correção aplicada e impacto futuro.
5. **Zero *scope creep*:** se o agente identificar durante a codificação um débito técnico, melhoria visual ou risco de segurança/UX fora do escopo do mínimo funcional da etapa, **não refatorar fora do plano** — anotar na tabela adequada (`LAP-xx`, `ERR-xx` ou nota para a Fase 3.3) e comunicar no relatório da etapa.

### Fase C — Registro de Progresso e Entrega para Validação Manual (`Aguardando Validação`)
Somente com `TP-xx.x`, regressão e build/lint 100% verdes:
1. **Atualizar `Docs/PLANO_IMPLANTACAO.md`:**
   * **Seção 2 (Painel de Progresso):** Status → `Aguardando Validação`; Testes Preliminares → `Passando (N/N)`.
   * **Seção 3 (Detalhamento da Etapa):** atualizar a coluna `Status` de cada `TP-xx.x` para `Passando` e preencher o bloco *Registro de Execução* (data, iteração atual, lista resumida de arquivos criados/alterados, comandos rodados e evidência objetiva de saída dos testes).
   * **Seção 13 (CHANGELOG e Erros `ERR-xx`):** registrar a entrada da etapa/iteração na Seção `13.1` (com status `Em Validação`) e todos os eventuais erros relevantes na Seção `13.2` (`ERR-xx`).
2. **Atualizar `Docs/STATUS.md`** refletindo a etapa atual em `Aguardando Validação`.
3. **Apresentar ao usuário o Relatório de Entrega da Etapa** (seguindo o modelo padronizado da skill):
   * Resumo objetivo do que foi implementado e IDs atendidos;
   * Lista concisa dos arquivos criados/alterados;
   * Evidências reais de execução (`TP-xx.x`, regressão, build/lint);
   * Erros/incidentes relevantes registrados (`ERR-xx`) ou pontos anotados para a Fase 3.3 (se houver);
   * **Comandos exatos e Roteiro de Validação Manual** passo a passo para o usuário testar ao vivo *(não iniciar servidor em background nem abrir processos persistentes sem o usuário pedir ou autorizar)*;
   * Pergunta direta solicitando a validação: *"Pode testar seguindo o roteiro acima e me dizer se aprova a etapa ou se encontrou algum bug/ajuste?"*.

### Fase D — Ciclo Iterativo de Feedback (`Em Ajuste`) e Triagem Rigorosa
Quando o usuário retornar da validação manual com observações, bugs ou ideias:
1. **Classificar cada apontamento explicitamente com o usuário antes de alterar código**, seguindo a governança da Seção 5 do `Docs/PLANO_IMPLANTACAO.md`:

| Tipo de Retorno do Usuário | Ação Obrigatória do Agente | Atualização no `Docs/PLANO_IMPLANTACAO.md` |
| :--- | :--- | :--- |
| **1. Bug / falha no mínimo funcional da etapa** | Mudar status da etapa para **`Em Ajuste`**, alinhar qualquer dúvida sobre o comportamento esperado, corrigir o código/testes, re-executar `TP-xx.x` + regressão + build/lint e retornar para `Aguardando Validação` (quantas iterações forem necessárias). | Seção 2 (`Em Ajuste` → `Aguardando Validação`), Seção 3 (incrementar contador de iterações), Seção 13.1 (`Ajuste`), Seção 13.2 (`ERR-xx` se relevante) e `Docs/STATUS.md`. |
| **2. Lapidação pequena não-bloqueante (`LAP-xx`)** | Confirmar com o usuário que não impede a validação do mínimo funcional e **anotar na Seção 8** sem bloquear a aprovação da etapa. | Seção 8 (`LAP-xx` com destino: Iteração Lapidação ou Fase 3.3) e menção no *Registro de Execução* da Seção 3. |
| **3. Ajuste grande / melhoria para versões futuras (`MEL-xx`)** | **Não implementar durante o MVP.** Explicar o impacto no recorte do MVP, registrar na Seção 8 e Seção 10 com portão obrigatório de **passar pelo QA primeiramente** antes de entrar em futuras versões. | Seção 8 (`MEL-xx`) + Seção 10 (Backlog Pós-MVP / Fila de QA) e menção na Seção 3. |
| **4. Mudança excepcional de escopo ou lacuna em `BRD`/`PRD`/`TRD`** | **Pausar codificação**, explicar o impacto técnico e documental, obter aprovação explícita e **sincronizar formalmente `BRD`/`PRD`/`TRD` e `PLANO_IMPLANTACAO.md`** antes de alterar o código. | Documentos de origem + Seção 3/5/13.1 (`Sincronização`) do `PLANO_IMPLANTACAO.md`. |

2. Se o retorno envolver múltiplos itens mistos (ex.: 1 bug + 1 lapidação + 1 melhoria grande), apresentar a tabela de classificação ao usuário para confirmação rápida antes de executar o ajuste.

### Fase E — Aprovação Formal, Git Transparente e Encerramento da Etapa (ou do MVP)
Somente após o usuário declarar aprovação explícita (*"Aprovada"*, *"De acordo"*, *"Pode fechar a etapa"*):

1. **Consolidar a documentação viva:**
   * **`Docs/PLANO_IMPLANTACAO.md`:**
     * Seção 2: Status → **`Aprovada`**; Aprovação do Usuário → `Aprovada em YYYY-MM-DD`;
     * Seção 3 (*Registro de Execução*): preencher data final, número de iterações de ajuste, evidências finais, `Aprovado por: Usuário em YYYY-MM-DD` e observações/encaminhamentos (`LAP-xx` / `MEL-xx` / `ERR-xx`);
     * Seção 13.1 (`CHANGELOG`): atualizar o status da entrada da etapa para **`Aprovada`** (e registrar o hash/branch do commit caso o usuário execute ou autorize o commit);
     * Seção 13.2 (`ERR-xx`): confirmar que todos os incidentes da etapa têm causa raiz, ação e status final (`Resolvido` | `Monitorar` | `Pendente Ajuste Futuro` | `Enviado para Fase 3.3` | `Enviado para QA`).
   * **`Docs/STATUS.md`:** registrar a etapa como `Aprovada`, destacar decisões técnicas relevantes e atualizar o próximo passo (`ETP-XX` seguinte ou Fase 3.3).

2. **Protocolo de Versionamento Git (Consulta Prévia e Transparência Total):**
   Se o projeto utilizar Git (conforme Seção 5 do `Docs/PLANO_IMPLANTACAO.md`):
   * Inspecionar `git status`, `git branch` e diff resumido (`git diff --stat`) **sem fazer alterações ainda**.
   * **Apresentar obrigatoriamente ao usuário o Resumo Completo do Commit Proposto**, informando tudo antes de qualquer comando:
     * **Branch atual** e, se a estratégia for *branch por etapa*, **branch de destino e plano de merge**;
     * **Lista completa de arquivos** que serão incluídos no commit (criados, modificados e removidos), confirmando explicitamente que **nenhum `.env`, credencial ou arquivo temporário** está incluído;
     * **Mensagem de commit completa** (título padronizado, ex.: `feat(ETP-01): ...` + corpo listando entregas, testes `TP-xx.x` validados e eventuais referências de `ERR-xx`);
     * **Comandos Git exatos** que seriam executados (ex.: `git add ...`, `git commit -m ...`).
   * **Perguntar explicitamente ao usuário:** deseja que eu execute o commit local agora, prefere ajustar a mensagem/arquivos ou prefere fazer o commit manualmente?
   * **Regra de segurança:** nunca executar `git push`, `git reset --hard`, `git rebase -i`, `git checkout -- .` ou qualquer comando destrutivo sem autorização expressa. Caso o commit seja executado, atualizar a coluna `Commit / Branch` na Seção 13.1 do `Docs/PLANO_IMPLANTACAO.md`.

3. **Encaminhamento após Aprovação:**
   * **Se ainda houver etapas pendentes (`ETP-XX`):** orientar o usuário a executar **`/encerrar`** para salvar o estado da sessão e iniciar a próxima etapa em um **chat novo e limpo** acionando diretamente **`/executar-etapa`** (lembrando que ele pode consultar o chat fixo `/init-projeto` para acompanhar o progresso geral).
   * **Se concluiu correções pontuais pós-auditoria:** atualizar `Docs/STATUS.md` zerando os testes `Red` e apontando para **`/auditoria-qa` (Re-auditoria)**, recomendando `/encerrar` e abertura de um chat novo com `/auditoria-qa`.
   * **Se esta foi a última etapa do MVP (`ETP-NN`):**
     1. Revisar com o usuário todos os itens do **Marco de Encerramento do MVP (Seção 9)** do `Docs/PLANO_IMPLANTACAO.md`:
        * Todas as etapas `ETP-00`..`ETP-NN` estão `Aprovada`;
        * Suite completa de regressão (`TP-xx.x` de todas as etapas) + build/lint passando 100%;
        * Todos os fluxos ponta a ponta do `MVP (Essencial)` validados pelo usuário em execução real;
        * Seção 8 revisada (`LAP-xx` encaminhados para lapidação/Fase 3.3 e `MEL-xx` grandes confirmados na fila de **QA para versões futuras**);
        * Seção 13 (`CHANGELOG` e `ERR-xx`) atualizada e eventuais erros marcados para ajuste futuro encaminhados para a Fase 3.3 ou fila de QA.
     2. Após confirmação do usuário, alterar o cabeçalho de `Docs/PLANO_IMPLANTACAO.md` para **`Status: MVP Concluído`** e atualizar `Docs/STATUS.md` apontando para a **Fase 3.3 (`auditoria-qa`)**.
     3. Recomendar `/encerrar` e abertura de um **chat novo e limpo** acionando diretamente `/auditoria-qa` (ou consultar o chat fixo `/init-projeto`).

---

## 4. Integração com a Seção 13 do `Docs/PLANO_IMPLANTACAO.md` (CHANGELOG e Erros `ERR-xx`)

Para garantir rastreabilidade técnica contínua durante toda a implantação sem criar arquivos redundantes, a skill `executar-etapa` mantém viva a **Seção 13** do `Docs/PLANO_IMPLANTACAO.md`:

### 4.1. Subseção `13.1. CHANGELOG da Implantação`
Registra cronologicamente cada entrega relevante por etapa ou iteração de ajuste:
* **Colunas:** `Data` | `Etapa / Iteração` | `Tipo (Fundação / Entrega / Ajuste / Sincronização)` | `Resumo das Alterações (Arquivos / Entregas)` | `Commit / Branch` | `Status`
* **Regra:** toda etapa aprovada deve ter ao menos uma linha consolidada; rodadas relevantes de `Em Ajuste` ou sincronizações documentais também entram para preservar a linha do tempo real.

### 4.2. Subseção `13.2. Registro de Erros e Incidentes durante a Implantação (ERR-xx)`
Registra erros técnicos, de ambiente, de integração, regressões ou bugs relevantes descobertos durante a Fase 3.2 para apoiar manutenção, Fase 3.3 e futuros ajustes:
* **Colunas:** `ID` | `Etapa / Data` | `Descrição do Erro / Sintoma` | `Causa Raiz` | `Ação / Correção Aplicada` | `Impacto / Ajuste Futuro (Nenhum / Fase 3.3 / QA / Próxima Etapa)` | `Status`
* **Valores de Status:** `Resolvido` | `Monitorar` | `Pendente Ajuste Futuro` | `Enviado para Fase 3.3` | `Enviado para QA`.
* **Quando registrar:** sempre que um erro exigir investigação real, ultrapassar ajuste trivial de digitação, envolver incompatibilidade de biblioteca/ambiente, quebrar regressão, motivar uma rodada de `Em Ajuste` ou exigir acompanhamento em etapas futuras/Fase 3.3.

---

## 5. Adaptação por Perfil (Enxuto vs. Completo)

A disciplina central (bloqueio rígido, Micro-Plano validado antes do código, testes + regressão, validação manual, registro de progresso + Seção 13 e Git transparente) **é obrigatória em ambos os perfis**. A diferença está apenas no nível de concisão:

| Aspecto | Perfil Enxuto | Perfil Completo |
| :--- | :--- | :--- |
| **Micro-Plano e Relatório de Entrega** | Objetivo e direto (lista de arquivos, IDs, `TP-xx.x` e roteiro manual) | Detalhado com rastreabilidade explícita a `ADR-xx`, `DIR-xx`, `RSK-xx`, `CA-xx.x` BDD e impactos cruzados |
| **Registro de Execução e Seção 13 (`CHANGELOG` / `ERR-xx`)** | Obrigatório e enxuto (foco em arquivos-chave, evidência de testes e erros relevantes) | Obrigatório e completo (inclui comandos exatos, detalhes de migração/seed, cobertura de `CA-xx.x` e análise de causa raiz em `ERR-xx`) |
| **Triagem `LAP-xx` / `MEL-xx` (QA) e Git Transparente** | Obrigatório | Obrigatório |

---

## 6. Critérios de Qualidade da Skill (`Template/.agents/skills/executar-etapa/`)

Antes de considerar a skill pronta dentro de `Template/`:
- [ ] `Template/.agents/skills/executar-etapa/SKILL.md` possui *frontmatter* YAML com `name: executar-etapa` e `description:` em linha única (reconhecimento nativo no menu `/`).
- [ ] O `SKILL.md` permanece enxuto (divulgação progressiva), delegando os modelos detalhados de interação (Micro-Plano, Relatório de Entrega e Proposta Completa de Commit Git) para `resources/modelos_interacao_etapa.md`.
- [ ] Todo o conteúdo dentro de `Template/.agents/skills/executar-etapa/` é **100% genérico** (zero referências a `Documentos/` ou a este repositório).
- [ ] A skill implementa fielmente o contrato completo de `Docs/PLANO_IMPLANTACAO.md` (incluindo a nova Seção 13 sincronizada com `plano-implantacao`).
- [ ] As diretrizes de segurança de skills são integralmente respeitadas (sem envio de segredos, sem comandos destrutivos sem autorização, respeito rígido às fronteiras do SDD).
