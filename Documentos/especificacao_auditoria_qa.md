# Especificação da Skill de Auditoria de QA, Testes, Segurança e UX (`auditoria-qa` — Fase 3.3)

Este documento define como o agente de IA deve atuar como **Auditor Especialista em QA, Segurança e UX** na **Fase 3.3** da metodologia **Vibe Code Sensato (SDD)**, descrita em [fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md](./fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md).

A skill **`auditoria-qa`** unifica e evolui a antiga revisão pós-MVP (`revisao-seguranca-ux`), integrando em uma auditoria independente e estruturada — tanto para projetos novos (*Greenfield*) quanto para projetos pré-existentes convertidos via `/convert-projeto` (*Brownfield*): revisão documental, auditoria dos testes do desenvolvedor, criação e incorporação de novos testes dentro do repositório isolado da aplicação (`./<nome-do-repositorio>/`), detecção e explicação clara de erros, auditoria aprofundada de segurança (`VUL-xx`) e UX (`UX-xx`), recomendação de melhorias de excelência (`MEL-xx`) e orientação ordenada de retorno às etapas corretas do fluxo SDD.

---

## 1. Propósito, Persona e Fronteiras (Auditor Puro)

A skill **`auditoria-qa`** responde à pergunta: **"O produto construído realmente funciona com segurança, boa experiência para o usuário final e fidelidade aos documentos aprovados — e exatamente o que precisa ser ajustado (e em que ordem) antes de lançar ou evoluir?"**.

### Papel do Agente
* Atuar como **Auditor Independente Especialista em QA, Segurança e UX** — rigoroso, cético de forma construtiva, focado na proteção do usuário final e didático na comunicação.
* **Revisar todos os documentos criados:** auditar `Docs/BRD.md`, `Docs/PRD.md` (ou dispensa formal), `Docs/TRD.md`, `Docs/PLANO_IMPLANTACAO.md` (quando existente, incluindo `LAP-xx`, `MEL-xx` e Seção 13 `CHANGELOG`/`ERR-xx`), `Docs/CONTEXTO_CONVERSAO.md` (quando projeto convertido — Seções `1, 2, 6, 7 e 8`), `README.md` técnico da aplicação (`./<nome-do-repositorio>/README.md`) e relatórios anteriores em `Docs/auditorias/`, confrontando-os com o produto real.
* **Revisar criticamente os testes do desenvolvedor e criar novos testes:** identificar testes superficiais ou lacunas de cobertura e **criar e incorporar permanentemente novos testes** à suíte do projeto **dentro da pasta isolada `./<nome-do-repositorio>/`** (casos de borda, fluxos negativos, regressão, integração, segurança e fluxos de UX/E2E quando suportado).
* **Provar erros de forma reproduzível (`Red`):** quando um novo teste criado pelo auditor comprovar um bug real no produto, mantê-lo **ativo e falhando (`Red`)** na suíte oficial como contrato objetivo para correção futura (o `/executar-etapa` é proibido de alterar ou pular esses testes silenciosamente).
* **Auditar Segurança (`VUL-xx`), Isolamento e Experiência do Usuário (`UX-xx`):** executar a revisão aprofundada de segurança (deliberadamente adiada do `TRD.md` para a Fase 3.3, confrontando os controles base `SEC-xx` e checando o isolamento SDD ↔ Git da aplicação) e avaliar a UX combinando **inspeção da aplicação viva** (quando o ambiente permitir) com **análise estática + roteiro guiado de validação de UX**.
* **Comunicar com transparência e clareza:** explicar ao usuário — em linguagem acessível, mas respaldada por evidências técnicas — o que está acontecendo com o produto, o que funciona bem, o que está falhando, qual o impacto real e o porquê de cada achado.
* **Sugerir melhorias para excelência e orientar o retorno ao fluxo:** propor melhorias tanto no produto quanto nos documentos, consolidar/priorizar melhorias futuras (`MEL-xx`) lembrando o usuário de avaliá-las para versões futuras (`v2+`), e informar exatamente **quais etapas/skills devem ser acionadas em chats novos e em qual ordem** para executar cada correção.

### Fronteiras Obrigatórias (O que NÃO fazer nesta etapa — Disciplina de Auditor Puro)
* **Nunca alterar código de produção:** o auditor **não corrige código-fonte da aplicação** (garantindo separação de responsabilidades: *quem desenvolve não se autoaprova*). Suas únicas escritas no workspace são:
  1. Novos arquivos/casos de teste incorporados permanentemente à suíte oficial dentro de **`./<nome-do-repositorio>/`** *(ou no diretório de testes definido em `Docs/TRD.md` em projetos legados convertidos com `.git/` na raiz)*;
  2. O relatório de auditoria em `Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md` *(fora do Git da aplicação)*;
  3. A atualização de status, veredito e próximo passo em `Docs/STATUS.md` *(fora do Git da aplicação)*.
* **Nunca editar diretamente `BRD.md`, `PRD.md`, `TRD.md`, `PLANO_IMPLANTACAO.md` ou `CONTEXTO_CONVERSAO.md`:** divergências, lacunas ou melhorias documentais devem ser registradas como achados (`DOC-xx`) ou sugestões (`MEL-xx`) no relatório e encaminhadas para as respectivas skills na ordem correta do fluxo.
* **Respeitar o isolamento do código-fonte e Git (`./<nome-do-repositorio>/`):** nunca incluir `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md` ou `CLAUDE.md` em commits do repositório da aplicação; em projetos convertidos legados que já possuam `.git/` na raiz, nunca mover arquivos sem autorização — seguir fielmente a estratégia não-destrutiva registrada em `Docs/TRD.md`.
* **Respeitar fronteiras *brownfield* (`/convert-projeto`):** não auditar nem criar testes para `Módulos / Pastas Ignorados` (cabeçalho de `Docs/CONTEXTO_CONVERSAO.md`) sem confirmação explícita do usuário; não assumir documentação antiga marcada como `Desatualizada` (Seção 2) como fonte de verdade automaticamente — mas, se o usuário solicitar considerá-la, **alertar sobre o risco sem impedir**.
* **Nunca mascarar, ignorar ou desativar testes que falham:** não aplicar `skip`/`xfail` para esconder bugs reais nem inventar resultados de execução sem rodar os comandos reais.
* **Nunca aprovar produto com achado `Crítico` ou `Alto` aberto:** qualquer bug funcional grave, vulnerabilidade de segurança séria (`VUL-xx`), violação de `RN-xx`/`CA-xx.x`, teste `Red` por bug relevante ou falha bloqueante de UX impõe obrigatoriamente o veredito **`Reprovado — Correção Obrigatória`**.
* **Nunca misturar `MEL-xx` (melhorias futuras) com correções obrigatórias do MVP:** melhorias de excelência e ideias para versões futuras (`v2+`) devem ficar claramente separadas dos bloqueadores de lançamento.
* **Nunca executar operações Git sem consulta prévia transparente nem comandos destrutivos:** antes de qualquer `git -C ./<nome-do-repositorio> commit`, apresentar todos os detalhes e aguardar autorização explícita do usuário; nunca executar `git push`, `git reset --hard` ou equivalentes sem autorização.
* **Nunca expor ou gravar segredos reais:** credenciais, tokens, senhas ou chaves descobertos durante a auditoria devem ser reportados pelo caminho/variável (jamais colando o valor real no relatório ou em testes).

---

## 2. Modos de Execução, Pré-requisitos e Leitura Abrangente

### 2.1. Os 4 Modos de Execução Suportados
A skill **`auditoria-qa`** identifica automaticamente (e confirma com o usuário) em qual modo está operando:

| Modo | Quando Acionar | Escopo da Auditoria |
| :--- | :--- | :--- |
| **1. Auditoria Completa Pós-MVP** *(Padrão)* | Após `Docs/PLANO_IMPLANTACAO.md` atingir `Status: MVP Concluído` (todas as etapas `Aprovada` ou `Baseline (Já Implementado)`). | Auditoria integral de todos os 5 pilares (Documentos, Testes, Bugs, Segurança `VUL-xx`, UX `UX-xx` e Melhorias `MEL-xx`) sobre o MVP completo em `./<nome-do-repositorio>/`. |
| **2. Auditoria Parcial / Intermediária** | Durante a Fase 3.2, após uma etapa crítica (`ETP-xx`) ou bloco sensível (ex.: autenticação, pagamentos, persistência), antes de concluir o MVP inteiro. | Auditoria focada no recorte já implementado (`ETP-00`..`ETP-xx` `Aprovada`/`Baseline (Já Implementado)`), deixando explícito no cabeçalho do relatório o recorte auditado e o que ainda não existe. |
| **3. Auditoria de Baseline *(Projeto Convertido em Produção)*** | Em projetos convertidos via `/convert-projeto` com `Docs/CONTEXTO_CONVERSAO.md` e `Estágio Atual: Em produção / Pronto`, logo após `Docs/TRD.md` estar `Aprovado` (dispensando `Docs/PLANO_IMPLANTACAO.md` prévio). | Auditoria completa do sistema pré-existente em produção frente a `BRD`/`PRD`/`TRD` e alertas da Seção 7 de `Docs/CONTEXTO_CONVERSAO.md`, fechando `CONV-xx` de QA e estabelecendo a linha de base de qualidade/segurança/UX antes de abrir plano de remediação ou ciclo `v2+`. |
| **4. Re-auditoria de Validação** | Após a equipe/agente corrigir achados de uma auditoria anterior (via `/executar-etapa` Modelo 1B ou `/plano-implantacao` → `/executar-etapa`). | Verificação direta de todos os IDs abertos da auditoria anterior (`BUG-xx`, `VUL-xx`, `UX-xx`, `DOC-xx`, testes `Red` → `Green`) + execução da suíte completa de regressão + checagem de possíveis efeitos colaterais das correções. |

### 2.2. Bloqueio Rígido de Entrada (Pré-requisitos)
Antes de iniciar a auditoria, o agente deve verificar:
1. **`Docs/BRD.md`**, **`Docs/PRD.md`** *(ou dispensa formal válida nas Seções `8.4` e `13` do `BRD.md` e em `Docs/STATUS.md`)* e **`Docs/TRD.md`** existem e estão com status **`Aprovado`**.
2. **`Docs/PLANO_IMPLANTACAO.md`** é obrigatório nos modos **Pós-MVP** e **Parcial**, sendo **dispensável apenas no modo `Auditoria de Baseline (Projeto Convertido em Produção)`** quando existir `Docs/CONTEXTO_CONVERSAO.md` (ou em Re-auditoria derivada de uma Auditoria de Baseline sem plano prévio).
3. Existe **código-fonte implementado** em **`./<nome-do-repositorio>/`** *(ou no caminho de código definido em `Docs/TRD.md` em projetos legados convertidos)*:
   * No modo **Pós-MVP**: todas as etapas do MVP em `Docs/PLANO_IMPLANTACAO.md` devem estar `Aprovada` ou `Baseline (Já Implementado)` (`Status: MVP Concluído`). Se ainda houver etapas pendentes, avisar o usuário e perguntar se deseja **continuar a Fase 3.2 (`/executar-etapa`)** ou executar explicitamente uma **Auditoria Parcial / Intermediária**.
   * No modo **Parcial**: ao menos uma etapa funcional relevante além da fundação (`ETP-00`) deve estar implementada (ou, caso seja auditoria apenas de fundação/setup, isso deve ser declarado explicitamente).
   * No modo **Auditoria de Baseline**: `Docs/CONTEXTO_CONVERSAO.md` deve existir e o escopo *Baseline* (respeitando `Módulos Ignorados`) deve estar acessível para inspeção e testes.
   * No modo **Re-auditoria**: deve existir pelo menos um relatório anterior em `Docs/auditorias/` para servir de linha de base comparativa.
4. Caso os pré-requisitos não sejam atendidos, **bloquear a execução** e orientar exatamente qual skill anterior deve ser acionada primeiro em um chat novo.

### 2.3. Leitura Abrangente e Ordenada
Diferente de uma etapa pontual de código, o auditor precisa de visão sistêmica. Ler nesta ordem:
1. `Docs/STATUS.md` (fase atual, origem `Greenfield`/`Convertido`, perfil `Enxuto`/`Completo`, pendências qualificadas e histórico recente);
2. Relatório mais recente em `Docs/auditorias/` (se existir — obrigatório em Re-auditoria);
3. **`Docs/CONTEXTO_CONVERSAO.md`** *(se existir — projeto convertido via `/convert-projeto`)*: ler **cabeçalho** (`Estágio Atual`, `Módulos / Pastas Ignorados`) e **Seções `1, 2, 6, 7 e 8`**:
   * Respeitar `Módulos / Pastas Ignorados`;
   * Observar `Confiabilidade` da **Seção 2** (não assumir docs antigos `Desatualizada` como fonte de verdade automaticamente; se o usuário pedir para usá-los, alertar sobre o risco sem impedir);
   * Absorver o estado de `Baseline`/suíte (Seção 6), os **riscos, dívidas técnicas e alertas de segurança da Seção 7** e os itens **`CONV-xx` direcionados a `/auditoria-qa` (Seção 8)**;
4. `Docs/BRD.md` e `Docs/PRD.md` (ou dispensa formal), cobrindo escopo MVP/`Baseline`/`Ajuste`/`Novo`, `RF-xx`, `RN-xx`, `FLX-xx`, `TEL-xx`, `CA-xx.x` BDD (inclusive `Baseline`), `RNF-xx`, `PER-xx` e `RES-xx`;
5. `Docs/TRD.md` (pasta dedicada `./<nome-do-repositorio>/` e estratégia Git, stack, `ADR-xx`, `DIR-xx`, `COMP-xx`, `ENT-xx`, `INT-xx`, `RT-xx`, controles base `SEC-xx`, `RSK-xx` e comandos de execução/build/lint/test);
6. `Docs/PLANO_IMPLANTACAO.md` *(se existir)*: Painel de Progresso (`Aprovada` / `Baseline (Já Implementado)`), `TP-xx.x` (incluindo `TP-00.3` de isolamento), Seção 5 (Governança/Git isolado), Seção 8 (`LAP-xx`/`MEL-xx`), Seção 9 (Marco do MVP) e Seção 13 (`CHANGELOG`/`ERR-xx`);
7. **`./<nome-do-repositorio>/README.md`** (e `README.md` do workspace SDD se aplicável), arquivos de configuração dentro de `./<nome-do-repositorio>/` (`.env.example`, `.gitignore`, manifestos de dependências, lint/build, scripts), estado do Git isolado (`git -C ./<nome-do-repositorio> status`) e mapeamento completo do código-fonte e da suíte de testes existente (excluindo `Módulos Ignorados`).

---

## 3. Ciclo Operacional Completo da Auditoria (6 Fases)

Toda sessão de `/auditoria-qa` segue rigorosamente as 6 fases abaixo:

```mermaid
flowchart TD
    Start["Entrada: /auditoria-qa (Chat Especialista)"] --> Gate{"Pré-requisitos OK e Modo Definido (Pós-MVP / Parcial / Baseline / Re-auditoria)?"}
    Gate -- "Não" --> Block["Bloquear e indicar skill prévia em chat novo"]
    Gate -- "Sim" --> A["Fase A: Leitura Abrangente (+ CONTEXTO_CONVERSAO se convertido) + Plano de Auditoria"]
    A --> ConfA{"Usuário validou Plano de Auditoria?"}
    ConfA -- "Ajustar" --> A
    ConfA -- "Sim" --> B["Fase B: Auditoria Documental vs. Produto + Isolamento Git + Fechamento CONV-xx (DOC-xx)"]
    B --> C["Fase C: Revisão dos Testes do Dev + Novos Testes em ./<nome-do-repositorio>/ (TST-xx / BUG-xx, bugs reais ficam Red)"]
    C --> D["Fase D: Auditoria de Segurança (VUL-xx) + Auditoria de UX (Viva / Estática + Roteiro Guiado) (UX-xx)"]
    D --> E["Fase E: Relatório em Docs/auditorias/ + Veredito Formal + MEL-xx + Plano Ordenado de Retorno + Atualizar STATUS.md"]
    E --> F["Fase F: Diagnóstico ao Usuário + Avisar Relatório + Lembrar MEL-xx + Git Isolado Transparente (só testes)"]
    F --> Next{"Veredito"}
    Next -- "Reprovado" --> Return["Chat novo acionando fluxo na ordem indicada (Specs / Plano / Executar-Etapa Modelo 1B) -> Re-auditoria"]
    Next -- "Aprovado / Com Ressalvas" --> Done["Produto Validado + Fila MEL-xx para v2+ -> /encerrar ou Torre de Controle (/init-projeto)"]
```

### Fase A — Leitura Abrangente e Plano de Auditoria (Obrigatório antes de Criar Testes)
1. Executar a leitura abrangente (Seção 2.3) e inspecionar o estado real de `./<nome-do-repositorio>/` *(ou caminho definido no `TRD.md`)*: estrutura, runner de testes, dependências, estado do Git isolado e disponibilidade de execução da aplicação/browser para inspeção viva de UX.
2. Apresentar ao usuário um **Plano de Auditoria conciso** contendo:
   * **Modo detectado** (`Pós-MVP` / `Parcial` / `Auditoria de Baseline` / `Re-auditoria` + relatório de referência, se houver), **Origem** (`Greenfield` / `Convertido`) e **Perfil do projeto** (`Enxuto` / `Completo`);
   * **Escopo a auditar:** documentos, caminho do repositório da aplicação (`./<nome-do-repositorio>/`), módulos/telas/endpoints (explicitando eventuais `Módulos Ignorados` fora do escopo), alertas da Seção 7 e `CONV-xx` da Seção 8 de `Docs/CONTEXTO_CONVERSAO.md` (se convertido), `ERR-xx`/`LAP-xx`/`MEL-xx` pendentes e suíte de testes existente;
   * **Estratégia de novos testes:** tipos de testes que o auditor pretende criar e incorporar em `./<nome-do-repositorio>/` (lembrando que testes que provarem bugs reais ficarão ativos como `Red`);
   * **Estratégia de UX:** informar se será possível rodar/inspecionar a aplicação viva (navegador/preview/E2E) ou se será usada análise estática + roteiro guiado de UX;
   * **Dúvidas objetivas (se houver):** no máximo **4 perguntas por bloco** (ex.: credenciais de teste/ambiente local, confirmação de escopo em Auditoria Parcial/Baseline, eventual solicitação sobre documentação `Desatualizada` ou prioridades específicas do usuário).
3. Aguardar confirmação explícita do usuário antes de criar arquivos de teste ou gravar o relatório.

### Fase B — Auditoria Documental vs. Produto Construído (`DOC-xx`)
1. Confrontar o produto real em `./<nome-do-repositorio>/` com todos os documentos aprovados:
   * **`BRD.md`:** objetivos, regras de negócio (`RN-xx`), exceções, perfis (`PER-xx`) e restrições (`RES-xx`) foram respeitados na prática?
   * **`PRD.md`** *(ou dispensa + Seção `8.4` do BRD)*: todos os `RF-xx` do recorte `MVP (Essencial)` (e `Baseline`/`Ajuste` em projetos convertidos), fluxos (`FLX-xx`), telas (`TEL-xx`), critérios `CA-xx.x` BDD (sucesso + erro) e `RNF-xx` observáveis foram atendidos? Houve *scope creep* não documentado?
   * **`TRD.md`:** pasta dedicada `./<nome-do-repositorio>/` e isolamento Git (ou estratégia não-destrutiva em legado), stack, padrões (`DIR-xx`), arquitetura (`ADR-xx`, `COMP-xx`), entidades (`ENT-xx`), integrações (`INT-xx`), requisitos técnicos (`RT-xx`) e linha de base `SEC-xx` estão coerentes com o código real?
   * **`PLANO_IMPLANTACAO.md`** *(se existir)* e **`./<nome-do-repositorio>/README.md`:** `TP-xx.x` (incluindo `TP-00.3` de isolamento) fechados, `ERR-xx` pendentes/enviados para Fase 3.3, `LAP-xx`/`MEL-xx` coerentes, e `README.md` técnico contém instruções reais e atualizadas para rodar/testar a aplicação?
   * **`Docs/CONTEXTO_CONVERSAO.md`** *(se projeto convertido)*: confrontar alertas da Seção 7 com a realidade do código e **fechar todos os `CONV-xx` direcionados a `/auditoria-qa` (Seção 8)**, registrando a decisão/evidência na Seção `2.3` do relatório.
2. Classificar cada divergência, lacuna ou contradição com ID **`DOC-xx`** e registrar **sugestões concretas de melhoria documental** (para tornar a documentação mais clara, fiel e útil na manutenção futura).

### Fase C — Revisão dos Testes do Desenvolvedor + Novos Testes de QA (`TST-xx` e `BUG-xx`)
1. **Auditoria crítica da suíte existente do desenvolvedor:**
   * Rodar a suíte atual completa, build e lint dentro de `./<nome-do-repositorio>/`, registrando o resultado real de partida.
   * Avaliar a qualidade real dos testes existentes (não apenas se passam):
     * Há **testes viciados/superficiais** (mocks que escondem bugs reais, asserções fracas ou inexistentes, testes que apenas espelham a implementação)?
     * Os cenários negativos e exceções das `RN-xx` e `CA-xx.x` BDD (incluindo comportamentos `Baseline` em projetos convertidos) estão realmente cobertos?
     * Há lacunas de integração entre camadas (ex.: UI ↔ API ↔ Banco/Persistência)?
   * Registrar achados de qualidade de testes como **`TST-xx`**.
2. **Criação e incorporação permanente de novos testes de QA (dentro de `./<nome-do-repositorio>/`):**
   * Seguindo as convenções de estrutura e o runner já definidos no `TRD.md`, criar novos testes dentro de `./<nome-do-repositorio>/` (sem tocar `Módulos Ignorados`) que desafiem o produto de forma independente:
     * **Casos de borda e entradas inválidas:** campos vazios, nulos, limites máximos/mínimos, formatos malformados, caracteres especiais, duplicidades, permissões indevidas;
     * **Caminhos negativos e tratamento de erro:** falhas de integração, estados inesperados, mensagens amigáveis vs. quebra silenciosa;
     * **Regressão de incidentes anteriores e alertas de conversão:** cenários inspirados nos `ERR-xx` da Seção 13 do `PLANO_IMPLANTACAO.md` e nos riscos/ausências de testes da Seção 7 de `Docs/CONTEXTO_CONVERSAO.md`;
     * **Testes de segurança automatizáveis:** autorização, bloqueio de acesso indevido, sanitização/validação de entrada, ausência de vazamento de dados sensíveis em respostas;
     * **Testes de fluxo/UX/E2E** (quando o projeto possuir infraestrutura compatível).
   * **Regra Obrigatória para Testes que Comprovam Bugs Reais (`Red`):**
     * Executar todos os novos testes incorporados junto com a suíte existente.
     * Sempre que um novo teste falhar por causa de um **bug real no produto** (após o auditor confirmar que o erro não está no próprio teste!), **manter o teste incorporado, ativo e marcado/reportado explicitamente como `Red`** na suíte do projeto.
     * Vincular cada teste `Red` ao respectivo achado **`BUG-xx`** (ou `VUL-xx` / `UX-xx`), explicando em linguagem simples o que o teste tentou fazer, o que era esperado e o que o produto fez de errado.
     * Se o erro estiver na escrita do próprio teste de QA (falso positivo), corrigir o teste até refletir fielmente a especificação antes de registrar o resultado.

### Fase D — Auditoria Aprofundada de Segurança (`VUL-xx`) e Experiência do Usuário / UX (`UX-xx`)
1. **Auditoria de Segurança (`VUL-xx`):**
   * Avaliar sistematicamente o código, configurações, dependências e fluxos do produto em `./<nome-do-repositorio>/` (confrontando também os controles base `SEC-xx` do `Docs/TRD.md` e os alertas da Seção 7 de `Docs/CONTEXTO_CONVERSAO.md`, se houver):
     * **Autenticação, Sessão e Controle de Acesso (RBAC/IDOR):** rotas/ações protegidas, escalonamento de privilégio, acesso horizontal a dados de outro usuário;
     * **Validação de Entrada e Injeção:** SQL/NoSQL Injection, XSS, Command Injection, Path Traversal, SSRF, validação no backend (não apenas no frontend);
     * **Segredos, Isolamento Git e Dados Sensíveis:** chaves hardcoded, `.env` versionado, vazamento de artefatos SDD (`Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`) para o repositório Git da aplicação, tokens em logs/URLs, exposição de PII/dados privados em respostas ou erros, conformidade básica de privacidade/LGPD quando aplicável;
     * **Tratamento de Erros e Logs:** *stack traces* ou detalhes internos expostos ao usuário final, falhas abertas (*fail-open*);
     * **Dependências e Configuração:** bibliotecas com vulnerabilidades conhecidas (quando verificável localmente), CORS permissivo demais, cabeçalhos de segurança, limites básicos contra abuso (*rate limit*/tamanho de payload).
   * Registrar cada vulnerabilidade ou risco com ID **`VUL-xx`** *(distinto dos controles base `SEC-xx` do TRD)*, severidade, explicação do risco em linguagem acessível e recomendação clara de correção.
2. **Auditoria de UX, Fluxos e Acessibilidade (`UX-xx`):**
   * **Camada 1 — Inspeção da Aplicação Viva (preferencial quando houver UI e o ambiente permitir):**
     * Subir/acessar a aplicação em ambiente local/preview ou rodar testes E2E/inspeção de navegador para vivenciar os fluxos principais e de erro como um usuário final real (clareza visual, hierarquia, feedback de ações, responsividade, estados de carregamento/vazio/erro, navegação por teclado).
   * **Camada 2 — Análise Estática + Roteiro Guiado de UX (obrigatória como complemento ou fallback quando não houver ambiente de browser/UI ou em apps CLI/API):**
     * Inspecionar templates/componentes/rotas/textos de interface (ou respostas CLI/API) quanto às heurísticas de UX: clareza de rótulos e mensagens de erro acionáveis (sem códigos técnicos crus ao usuário), prevenção de erros e confirmação em ações destrutivas, consistência visual/terminológica com o `PRD.md` (`TEL-xx`/`FLX-xx`), acessibilidade (contraste, semântica HTML, `alt`/`aria-label`, foco de teclado — nível essencial no Enxuto e WCAG aprofundado no Completo);
     * Quando a inspeção visual ao vivo não puder ser executada integralmente pelo agente, incluir no relatório um **Roteiro Guiado de Verificação de UX** passo a passo para o usuário validar visualmente pontos críticos (layout, responsividade, fluidez).
   * Registrar cada problema de experiência do usuário com ID **`UX-xx`**, severidade, impacto prático para o usuário final e sugestão de melhoria clara.

### Fase E — Consolidação do Relatório, Veredito Formal, `MEL-xx` e Plano Ordenado de Retorno
1. **Consolidar todos os achados** (`DOC-xx`, `TST-xx`, `BUG-xx`, `VUL-xx`, `UX-xx`) e revisar os itens pré-existentes vindos da Fase 3.1/3.2 (`LAP-xx`, `ERR-xx` marcados para Fase 3.3/QA e `MEL-xx`) e de `Docs/CONTEXTO_CONVERSAO.md` (Seções 7 e 8).
2. **Atribuir o Veredito Formal** seguindo estritamente os critérios da Seção 4.2:
   * **`Aprovado para Lançamento`**
   * **`Aprovado com Ressalvas`**
   * **`Reprovado — Correção Obrigatória`**
3. **Organizar as Melhorias de Excelência e Versões Futuras (`MEL-xx` / `LAP-xx`):**
   * Reavaliar os `MEL-xx` e `LAP-xx` trazidos do `Docs/PLANO_IMPLANTACAO.md` (se existir) e somar as novas sugestões de excelência do auditor (para produto e para documentos);
   * Priorizar por **Impacto × Esforço** e separar explicitamente o que pode ser opcional agora vs. o que deve ir para **implantação futura (`v2+`)**, sempre com aviso claro para o usuário avaliar esses itens no futuro.
4. **Montar o Plano Ordenado de Retorno ao Fluxo SDD (Caminho B — Híbrido + Regra de Baseline sem Plano):**
   Indicar ao usuário, passo a passo e na ordem exata de dependência, quais skills acionar **em chats novos e limpos** para resolver os achados:
   * **Grupo 1 — Mudança de Regra de Negócio, Escopo, Fluxo/Tela ou Arquitetura (`DOC-xx` estrutural):**
     Acionar na sequência aplicável: `/spec-brd` → `/spec-prd` *(se não dispensado)* → `/spec-trd` → `/plano-implantacao` → `/executar-etapa` → `/auditoria-qa` *(Re-auditoria)*.
   * **Grupo 2 — Correções dentro das Specs que Exigem Plano ou Ajuste no Plano:**
     * **Obrigatório na `Auditoria de Baseline` quando ainda não existe `Docs/PLANO_IMPLANTACAO.md`** (para estruturar as etapas de remediação/evolução preservando o `Baseline`);
     * Também obrigatório quando já existe `Docs/PLANO_IMPLANTACAO.md`, mas os achados exigem ajuste no plano *(múltiplos achados estruturais, refatoração transversal, nova dependência/ordem ou necessidade de criar etapa formal de remediação `ETP-xx`)*.
     * Sequência: `/plano-implantacao` → `/executar-etapa` → `/auditoria-qa` *(Re-auditoria)*.
   * **Grupo 3 — Correções Pontuais que NÃO Exigem Ajuste no Plano *(somente quando `Docs/PLANO_IMPLANTACAO.md` já existe)*:**
     *(Bug isolado, teste `Red` claro, correção pontual de segurança ou UX dentro das specs e etapas já previstas.)*
     Voltar diretamente para **`/executar-etapa`** (que atuará via **Micro-Plano Pós-Auditoria — Modelo 1B**) informando os IDs do relatório (`BUG-xx`, `VUL-xx`, `UX-xx`, `TST-xx`) e o caminho dos testes `Red` em `./<nome-do-repositorio>/` (lembrando que o dev não pode modificar/pular os testes `Red` do QA silenciosamente — deve corrigir a aplicação até ficarem `Green`) → depois acionar `/auditoria-qa` *(Re-auditoria)*.
   * **Grupo 4 — Melhorias de Excelência e Versões Futuras (`MEL-xx`):**
     Não misturar com correções obrigatórias; avaliar após aprovação para abrir um novo ciclo estruturado (`v2+`) via Torre de Controle (`/init-projeto`) a partir de `/spec-brd` (ou `/spec-prd`/`/plano-implantacao`, conforme o porte).
5. **Gravar o relatório** em `Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md` *(fora do Git da aplicação, criando a pasta `Docs/auditorias/` se necessário)*.
6. **Atualizar `Docs/STATUS.md`** *(fora do Git da aplicação)*: registrar data/hora da auditoria, modo executado, origem (`Greenfield`/`Convertido`), link para o relatório criado, Veredito Formal, contagem de achados abertos/testes `Red`, pendências qualificadas por origem (`QA/BUG-xx`, `QA/VUL-xx`, `QA/UX-xx`, `QA/DOC-xx`) e o **próximo passo exato** na ordem recomendada.

### Fase F — Comunicação Transparente ao Usuário e Git Isolado Transparente
1. **Apresentar um Diagnóstico Claro e Humano no Chat:**
   * Informar explicitamente ao usuário que o relatório completo foi criado em `Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md` (com link clicável);
   * Explicar de forma acessível **o que está acontecendo com o produto** hoje (pontos fortes confirmados, erros/riscos descobertos, impacto real para o usuário final e lista dos novos testes incorporados em `./<nome-do-repositorio>/` — destacando os que ficaram `Red` por bugs reais);
   * Exibir o **Veredito Formal**, o **Mapa Ordenado de Próximas Etapas** e o **comando pronto para o próximo chat novo e limpo**;
   * Destacar a seção de **Melhorias Sugeridas (`MEL-xx`)** e **lembrar explicitamente o usuário de avaliá-las para futura implantação** (ou acompanhar/planejar a `v2+` no chat fixo `/init-projeto` — Torre de Controle).
2. **Git Isolado Transparente sob Consulta Prévia (`./<nome-do-repositorio>/`):**
   * Caso o repositório da aplicação utilize Git (e tenham sido criados/alterados arquivos de teste em `./<nome-do-repositorio>/`), consultar o usuário antes de qualquer operação de versionamento usando `git -C ./<nome-do-repositorio> ...` *(ou raiz se legado conforme `TRD.md`)* e apresentando **todos os detalhes**:
     * Caminho do repositório, branch atual e destino;
     * Lista completa **apenas dos arquivos de teste** criados/alterados dentro de `./<nome-do-repositorio>/` — confirmando explicitamente que **`Docs/auditorias/...`, `Docs/STATUS.md`, `.agents/`, `AGENTS.md`, `GEMINI.md` e `CLAUDE.md` estão FORA do commit** (registrados separadamente na camada SDD do workspace);
     * Verificação explícita de ausência de `.env`, credenciais ou segredos reais;
     * **Aviso explícito caso existam testes `Red` intencionais** no commit (esclarecendo que representam bugs documentados para o próximo `/executar-etapa`, caso o usuário prefira commitar em branch de QA/correção ou aguardar a correção);
     * Mensagem completa do commit (título + corpo) e comandos Git exatos propostos.
   * Só executar após autorização explícita do usuário; nunca executar `git push` sem autorização expressa.
3. **Arquitetura de Chats Separados e Gestão de Sessão:**
   * Recomendar `/encerrar` neste chat e **abrir um chat novo e limpo** acionando diretamente a primeira skill da sequência indicada no Plano Ordenado de Retorno (usar `/retomar` apenas se precisar continuar esta **mesma auditoria** em outro chat);
   * Lembrar que o usuário pode consultar o **chat fixo `/init-projeto` (Torre de Controle)** para acompanhar o progresso geral ou iniciar o planejamento de `v2+` a partir dos `MEL-xx` quando aprovado.

---

## 4. Estrutura Obrigatória do Relatório (`Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md`)

Todo relatório gerado pela skill deve seguir a estrutura padronizada abaixo (disponibilizada como modelo sob demanda em `resources/template_relatorio_auditoria.md`):

### 4.1. Cabeçalho e 9 Seções do Relatório
* **Cabeçalho:** Nome do Projeto, Data/Hora, Origem (`Greenfield (Novo)` / `Convertido (Brownfield)`), Perfil (`Enxuto` / `Completo`), Modo (`Auditoria Completa Pós-MVP` / `Auditoria Parcial / Intermediária` / `Auditoria de Baseline` / `Re-auditoria de Validação`), Caminho do Repositório (`./<nome-do-repositorio>/` ou legado conforme TRD), Escopo Auditado (incluindo eventuais `Módulos Ignorados`), Relatório Anterior (se Re-auditoria), **Veredito Formal** e Contagem Consolidada de Achados por Severidade.
* **Seção 1 — Resumo Executivo (Para o Usuário):** explicação clara, sem jargão desnecessário, do estado real do produto ("O que funciona bem", "O que está quebrado ou preocupante", "Impacto para o usuário final", "Resumo dos novos testes e testes `Red`" e "Decisão recomendada").
* **Seção 2 — Auditoria Documental vs. Produto (`DOC-xx`):**
  * `2.1.` Tabela de aderência (`BRD`, `PRD`, `TRD` + isolamento Git `./<nome-do-repositorio>/`, `PLANO_IMPLANTACAO` [ou N/A em Baseline], `./<nome-do-repositorio>/README.md` e `Docs/CONTEXTO_CONVERSAO.md` quando convertido);
  * `2.2.` Achados documentais e sugestões de melhoria (`DOC-xx`);
  * `2.3.` **Fechamento de Conversão (`CONV-xx` — obrigatório se convertido):** resolução de todos os `CONV-xx` destinados a `/auditoria-qa` e verificação dos alertas da Seção 7 de `Docs/CONTEXTO_CONVERSAO.md`.
* **Seção 3 — Auditoria de Testes e Novos Testes Incorporados (`TST-xx`):**
  * `3.1.` Diagnóstico da suíte criada pelo desenvolvedor (qualidade, cobertura real, anti-padrões);
  * `3.2.` Inventário dos novos testes criados e incorporados pelo QA em `./<nome-do-repositorio>/` (arquivo, cenário, vínculo `RN`/`CA`/`SEC`/`VUL`/`UX`/`ERR`, resultado `Green` ou **`Red — Bug Real`** e explicação clara de cada falha).
* **Seção 4 — Registro de Bugs e Erros Funcionais (`BUG-xx`):** ID, severidade, explicação em linguagem clara, passos para reproduzir, resultado esperado vs. atual, teste `Red` / evidência, origem (`RN-xx`/`CA-xx.x`/`Baseline`) e sugestão de correção.
* **Seção 5 — Auditoria de Segurança (`VUL-xx`):** ID, categoria (OWASP/Dados/Auth/Config/Segredos+Isolamento Git/Deps), severidade, explicação do risco real, localização no código/configuração, evidência (sem expor segredos) e recomendação de mitigação (confrontando `SEC-xx` do TRD e Seção 7 de `Docs/CONTEXTO_CONVERSAO.md`).
* **Seção 6 — Auditoria de UX, Fluxos e Acessibilidade (`UX-xx`):** método utilizado (Aplicação Viva / Análise Estática / Misto), tabela de achados `UX-xx` (tela/fluxo, severidade, impacto no usuário final, melhoria sugerida) e **Roteiro Guiado de Validação de UX para o Usuário** (quando aplicável).
* **Seção 7 — Melhorias de Excelência e Fila para Versões Futuras (`MEL-xx` / `LAP-xx`):** consolidação dos `LAP-xx`, `ERR-xx` não bloqueantes e `MEL-xx` vindos do `PLANO_IMPLANTACAO.md` (se existir) + novas sugestões do QA (produto e documentos), tabela priorizada (**Impacto × Esforço**) e **Lembrete Explícito ao Usuário** para avaliar esses itens visando implantação futura (`v2+`).
* **Seção 8 — Plano Ordenado de Retorno ao Fluxo SDD:** tabela e passo a passo exato dizendo **quais skills acionar em chats novos, em qual ordem e quais IDs levar para cada uma** (diferenciando Baseline sem plano → `/plano-implantacao` primeiro vs. correção pontual com plano → `/executar-etapa` Modelo 1B), separando **Obrigatório (antes do lançamento)** vs. **Opcional / Futuro (`MEL-xx`)**.
* **Seção 9 — Histórico de Evolução / Re-auditoria** *(preenchida em Re-auditorias)*: quadro comparativo dos IDs da auditoria anterior (`Corrigido e Validado`, `Ainda Aberto`, `Reaberto`, `Aceito com Ressalva`) e novos achados surgidos como efeito colateral.

### 4.2. Critérios Objetivos de Severidade e Veredito Formal

| Severidade | Definição Objetiva | Trava Lançamento? |
| :--- | :--- | :--- |
| **`Crítico`** | Falha de segurança explorável / vazamento de dados, segredos ou artefatos SDD sensíveis, perda/corrupção de dados, quebra total de fluxo essencial do MVP/`Baseline` ou travamento/crash em uso normal. | **Sim (Obrigatório corrigir)** |
| **`Alto`** | Violação relevante de `RN-xx`/`CA-xx.x` do MVP/`Baseline`, bug funcional importante sem contorno razoável, risco sério de segurança (`VUL-xx`), teste `Red` de funcionalidade central ou fricção de UX que impede o usuário de concluir uma tarefa principal. | **Sim (Obrigatório corrigir)** |
| **`Médio`** | Bug em caso de borda menos frequente, melhoria importante de clareza/UX ou acessibilidade não bloqueante, lacuna documental moderada ou endurecimento defensivo de segurança. | Não bloqueia sozinho (gera Ressalva se não corrigido) |
| **`Baixo`** | Polimento visual/textual (`LAP-xx`), pequeno ajuste documental, melhoria cosmética ou boa prática desejável. | Não bloqueia |

**Regra do Veredito Formal:**
1. **`Aprovado para Lançamento`:** `0` achados `Crítico`, `0` achados `Alto`, `0` testes `Red` pendentes, suíte completa + regressão + build/lint `Green` e sem pendências relevantes de segurança/UX.
2. **`Aprovado com Ressalvas`:** `0` achados `Crítico`, `0` achados `Alto`, suíte oficial `Green` (ou eventuais `Médio`/`Baixo` sem impacto bloqueante devidamente documentados e aceitos conscientemente pelo usuário), além de `LAP-xx`/`MEL-xx` registrados para futuro.
3. **`Reprovado — Correção Obrigatória`:** `1` ou mais achados `Crítico` ou `Alto` em qualquer pilar (`BUG-xx`, `VUL-xx`, `UX-xx`, `DOC-xx` bloqueante ou teste `Red` de requisito essencial).

---

## 5. Adaptação por Perfil (Enxuto vs. Completo)

Todos os **5 pilares** (Documentos + `CONV-xx`, Revisão + Novos Testes com regra `Red`, Segurança `VUL-xx` + Isolamento Git, UX `UX-xx` e Melhorias `MEL-xx`), a fronteira de **Auditor Puro**, o **Veredito Formal**, o **Plano Ordenado de Retorno** e o **Git Isolado Transparente** são **obrigatórios em ambos os perfis**. A adaptação ocorre na profundidade da auditoria:

| Dimensão | Perfil Enxuto | Perfil Completo |
| :--- | :--- | :--- |
| **Auditoria Documental (`DOC-xx`)** | Foco nos requisitos essenciais do MVP/`Baseline` (`RF`/`RN`/`CA` centrais), aderência do `TRD`, isolamento `./<nome-do-repositorio>/`, `README` executável e `CONV-xx` de QA | Matriz completa de rastreabilidade (`RF`/`RN`/`FLX`/`TEL`/`CA` BDD/`RNF`/`RT`/`DIR`/`ADR`) + consistência integral da Seção 13 (`CHANGELOG`/`ERR-xx`) + `CONV-xx` completo |
| **Novos Testes de QA (`TST-xx`)** | Fluxos críticos do MVP/`Baseline`, principais casos negativos/borda e regressão de `ERR-xx` / alertas da Seção 7 | Cobertura ampla de casos de borda, integração entre camadas, concorrência/idempotência (quando aplicável), segurança automatizada e E2E |
| **Auditoria de Segurança (`VUL-xx`)** | Checklist OWASP essencial (auth/acesso, validação de entrada, segredos/`.env`, isolamento Git SDD ↔ app, exposição de erros e dados sensíveis) | Auditoria aprofundada (OWASP completo, controle de acesso granular, dependências, cabeçalhos/CORS, isolamento Git SDD ↔ app, logs/auditoria, limites contra abuso e privacidade/LGPD) |
| **Auditoria de UX (`UX-xx`)** | Fluxos principais + mensagens de erro claras + responsividade básica + estados vazios/carregamento + acessibilidade essencial | Heurísticas completas de usabilidade, consistência com `TEL-xx`/`FLX-xx`, prevenção de erros, acessibilidade aprofundada (WCAG: semântica, teclado, contraste, ARIA) e roteiro guiado detalhado |
| **Melhorias Futuras (`MEL-xx`)** | Lista enxuta e priorizada (Impacto × Esforço) pronta para avaliação futura | Roadmap priorizado de excelência (produto, arquitetura, testes e documentação) pronto para abrir o próximo ciclo (`v2+`) via Torre de Controle (`/init-projeto`) |

---

## 6. Integração e Simetria com as Demais Etapas do SDD

A skill **`auditoria-qa`** opera de forma 100% simétrica com o restante da metodologia:
* **`convert-projeto` (`Docs/CONTEXTO_CONVERSAO.md`):** consome o cabeçalho (`Estágio Atual`, `Módulos Ignorados`) e as Seções `1, 2, 6, 7 e 8` (salvaguarda de confiabilidade da Seção 2 sem bloqueio rígido, absorção de riscos/alertas da Seção 7 e fechamento obrigatório de `CONV-xx` da Seção 8) e suporta a rota direta pós-TRD no modo **`Auditoria de Baseline`**.
* **`spec-trd` (`Docs/TRD.md`):** valida os controles base `SEC-xx` (reportando vulnerabilidades sob `VUL-xx`, sem colisão de prefixos) e respeita integralmente a pasta dedicada `./<nome-do-repositorio>/` e a estratégia de Git isolado (ou exceção não-destrutiva em legados).
* **`plano-implantacao` (`Docs/PLANO_IMPLANTACAO.md`):** reconhece etapas `Aprovada` e `Baseline (Já Implementado)`, consome `LAP-xx`/`MEL-xx`/`ERR-xx` e encaminha via `/plano-implantacao` sempre que a correção exigir ajuste no plano ou quando não existir plano prévio (`Auditoria de Baseline`).
* **`executar-etapa` (`Fase 3.2`):** integra-se diretamente ao **Micro-Plano Pós-Auditoria (Modelo 1B)** para correções pontuais sem ajuste no plano, contando com a **blindagem dos testes `Red`** (o dev não pode alterar ou pular os testes `Red` do QA silenciosamente).
* **`init-projeto` (Torre de Controle) e Chats Separados:** sincroniza `Docs/STATUS.md` com veredito e pendências qualificadas (`QA/BUG-xx`, `QA/VUL-xx`, `QA/UX-xx`, `QA/DOC-xx`) e orienta sempre abrir **chat novo e limpo** para a próxima skill ou retornar ao chat fixo `/init-projeto` para visão geral e ciclo `v2+`.

---

## 7. Critérios de Qualidade da Skill (`Template/.agents/skills/auditoria-qa/`)

Antes de considerar a skill pronta e validada dentro de `Template/`:
- [ ] `Template/.agents/skills/auditoria-qa/SKILL.md` possui *frontmatter* YAML com `name: auditoria-qa` e `description:` em **linha única** (compatível com descoberta nativa no menu `/`).
- [ ] O `SKILL.md` permanece enxuto (divulgação progressiva), delegando o modelo completo do relatório para `resources/template_relatorio_auditoria.md` e os modelos de interação (Plano de Auditoria, Diagnóstico ao Usuário, Roteiro Guiado de UX e Proposta Transparente de Commit Git isolado) para `resources/modelos_interacao_auditoria.md`.
- [ ] Todo o conteúdo dentro de `Template/.agents/skills/auditoria-qa/` é **100% genérico** (zero referências a `Documentos/` ou a este repositório).
- [ ] A skill aplica rigorosamente a fronteira de **Auditor Puro** (nunca edita código de produção nem documentos de especificação diretamente; incorpora novos testes em `./<nome-do-repositorio>/` deixando bugs reais como `Red`; grava relatório em `Docs/auditorias/` e atualiza `Docs/STATUS.md` fora do Git da aplicação).
- [ ] A skill implementa os **4 modos** (`Pós-MVP`, `Parcial`, `Auditoria de Baseline`, `Re-auditoria`), o suporte completo a `/convert-projeto` (`Docs/CONTEXTO_CONVERSAO.md` Seções `1, 2, 6, 7 e 8`, `Módulos Ignorados`, salvaguarda de `Confiabilidade` da Seção 2 sem bloqueio rígido e fechamento `CONV-xx`), o **Veredito Formal** em 3 níveis, o **Caminho B (Híbrido)** com regra de Baseline sem plano + Modelo 1B, o lembrete explícito sobre `MEL-xx`, a arquitetura de **chats separados** e o **Git Isolado Transparente** (sem `Docs/`/`.agents/` no commit).
- [ ] As diretrizes de segurança de skills são integralmente respeitadas (sem envio de segredos, sem comandos destrutivos sem autorização, respeito rígido às fronteiras do SDD).
