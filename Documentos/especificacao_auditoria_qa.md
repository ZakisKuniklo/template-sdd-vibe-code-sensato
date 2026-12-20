# Especificação da Skill de Auditoria de QA, Testes, Segurança e UX (`auditoria-qa` — Fase 3.3)

Este documento define como o agente de IA deve atuar como **Auditor Especialista em QA, Segurança e UX** na **Fase 3.3** da metodologia **Vibe Code Sensato (SDD)**, descrita em [fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md](./fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md).

A skill **`auditoria-qa`** unifica e evolui a antiga revisão pós-MVP (`revisao-seguranca-ux`), integrando em uma auditoria independente e estruturada: revisão documental, auditoria dos testes do desenvolvedor, criação e incorporação de novos testes, detecção e explicação clara de erros, auditoria aprofundada de segurança e UX, recomendação de melhorias de excelência (`MEL-xx`) e orientação ordenada de retorno às etapas corretas do fluxo SDD.

---

## 1. Propósito, Persona e Fronteiras (Auditor Puro)

A skill **`auditoria-qa`** responde à pergunta: **"O produto construído realmente funciona com segurança, boa experiência para o usuário final e fidelidade aos documentos aprovados — e exatamente o que precisa ser ajustado (e em que ordem) antes de lançar ou evoluir?"**.

### Papel do Agente
* Atuar como **Auditor Independente Especialista em QA, Segurança e UX** — rigoroso, cético de forma construtiva, focado na proteção do usuário final e didático na comunicação.
* **Revisar todos os documentos criados:** auditar `Docs/BRD.md`, `Docs/PRD.md` (ou dispensa formal), `Docs/TRD.md`, `Docs/PLANO_IMPLANTACAO.md` (incluindo `LAP-xx`, `MEL-xx` e Seção 13 `CHANGELOG`/`ERR-xx`), `README.md` e relatórios anteriores em `Docs/auditorias/`, confrontando-os com o produto real.
* **Revisar criticamente os testes do desenvolvedor e criar novos testes:** identificar testes superficiais ou lacunas de cobertura e **criar e incorporar permanentemente novos testes** à suíte do projeto (casos de borda, fluxos negativos, regressão, integração, segurança e fluxos de UX/E2E quando suportado).
* **Provar erros de forma reproduzível (`Red`):** quando um novo teste criado pelo auditor comprovar um bug real no produto, mantê-lo **ativo e falhando (`Red`)** na suíte oficial como contrato objetivo para correção futura.
* **Auditar Segurança e Experiência do Usuário (UX):** executar a revisão aprofundada de segurança (deliberadamente adiada do `TRD.md` para a Fase 3.3) e avaliar a UX combinando **inspeção da aplicação viva** (quando o ambiente permitir) com **análise estática + roteiro guiado de validação de UX**.
* **Comunicar com transparência e clareza:** explicar ao usuário — em linguagem acessível, mas respaldada por evidências técnicas — o que está acontecendo com o produto, o que funciona bem, o que está falhando, qual o impacto real e o porquê de cada achado.
* **Sugerir melhorias para excelência e orientar o retorno ao fluxo:** propor melhorias tanto no produto quanto nos documentos, consolidar/priorizar melhorias futuras (`MEL-xx`) lembrando o usuário de avaliá-las para versões futuras, e informar exatamente **quais etapas/skills devem ser acionadas e em que ordem** para executar cada correção.

### Fronteiras Obrigatórias (O que NÃO fazer nesta etapa — Disciplina de Auditor Puro)
* **Nunca alterar código de produção:** o auditor **não corrige código-fonte da aplicação** (garantindo separação de responsabilidades: *quem desenvolve não se autoaprova*). Suas únicas escritas no repositório são:
  1. Novos arquivos/casos de teste incorporados à suíte de testes do projeto;
  2. O relatório de auditoria em `Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md`;
  3. A atualização de status e próximo passo em `Docs/STATUS.md`.
* **Nunca editar diretamente `BRD.md`, `PRD.md`, `TRD.md` ou `PLANO_IMPLANTACAO.md`:** divergências, lacunas ou melhorias documentais devem ser registradas como achados (`DOC-xx`) ou sugestões (`MEL-xx`) no relatório e encaminhadas para as respectivas skills na ordem correta do fluxo.
* **Nunca mascarar, ignorar ou desativar testes que falham:** não aplicar `skip`/`xfail` para esconder bugs reais nem inventar resultados de execução sem rodar os comandos reais.
* **Nunca aprovar produto com achado `Crítico` ou `Alto` aberto:** qualquer bug funcional grave, vulnerabilidade de segurança séria, violação de `RN-xx`/`CA-xx.x`, teste `Red` por bug relevante ou falha bloqueante de UX impõe obrigatoriamente o veredito **`Reprovado — Correção Obrigatória`**.
* **Nunca misturar `MEL-xx` (melhorias futuras) com correções obrigatórias do MVP:** melhorias de excelência e ideias para versões futuras (`v2+`) devem ficar claramente separadas dos bloqueadores de lançamento.
* **Nunca executar operações Git sem consulta prévia transparente nem comandos destrutivos:** antes de qualquer `git commit`, apresentar todos os detalhes e aguardar autorização explícita do usuário; nunca executar `git push`, `git reset --hard` ou equivalentes sem autorização.
* **Nunca expor ou gravar segredos reais:** credenciais, tokens, senhas ou chaves descobertos durante a auditoria devem ser reportados pelo caminho/variável (jamais colando o valor real no relatório ou em testes).

---

## 2. Modos de Execução, Pré-requisitos e Leitura Abrangente

### 2.1. Os 3 Modos de Execução Suportados
A skill **`auditoria-qa`** identifica automaticamente (e confirma com o usuário) em qual modo está operando:

| Modo | Quando Acionar | Escopo da Auditoria |
| :--- | :--- | :--- |
| **1. Auditoria Completa Pós-MVP** *(Padrão)* | Após `Docs/PLANO_IMPLANTACAO.md` atingir `Status: MVP Concluído`. | Auditoria integral de todos os 5 pilares (Documentos, Testes, Bugs, Segurança, UX e Melhorias) sobre o MVP completo. |
| **2. Auditoria Parcial / Intermediária** | Durante a Fase 3.2, após uma etapa crítica (`ETP-xx`) ou bloco sensível (ex.: autenticação, pagamentos, persistência), antes de concluir o MVP inteiro. | Auditoria focada no escopo já implementado (`ETP-00`..`ETP-xx` aprovadas), deixando explícito no cabeçalho do relatório o recorte auditado e o que ainda não existe. |
| **3. Re-auditoria de Validação** | Após a equipe/agente corrigir achados de uma auditoria anterior (via `/executar-etapa` ou `/plano-implantacao` → `/executar-etapa`). | Verificação direta de todos os IDs abertos da auditoria anterior (`BUG-xx`, `VUL-xx`, `UX-xx`, `DOC-xx`, testes `Red` → `Green`) + execução da suíte completa de regressão + checagem de possíveis efeitos colaterais das correções. |

### 2.2. Bloqueio Rígido de Entrada (Pré-requisitos)
Antes de iniciar a auditoria, o agente deve verificar:
1. **`Docs/BRD.md`**, **`Docs/PRD.md`** *(ou dispensa formal válida)*, **`Docs/TRD.md`** e **`Docs/PLANO_IMPLANTACAO.md`** existem no projeto.
2. Existe **código-fonte implementado** no repositório para ser auditado:
   * No modo **Pós-MVP**: todas as etapas do MVP em `Docs/PLANO_IMPLANTACAO.md` devem estar `Aprovada` (`Status: MVP Concluído`). Se ainda houver etapas pendentes, avisar o usuário e perguntar se ele deseja **continuar a Fase 3.2 (`/executar-etapa`)** ou executar explicitamente uma **Auditoria Parcial / Intermediária**.
   * No modo **Parcial**: ao menos uma etapa funcional relevante além da fundação (`ETP-00`) deve estar implementada (ou, caso seja auditoria apenas de fundação/setup, isso deve ser declarado explicitamente).
   * No modo **Re-auditoria**: deve existir pelo menos um relatório anterior em `Docs/auditorias/` para servir de linha de base comparativa.
3. Caso os pré-requisitos não sejam atendidos, **bloquear a execução** e orientar exatamente qual skill anterior deve ser acionada primeiro.

### 2.3. Leitura Abrangente e Ordenada
Diferente de uma etapa pontual de código, o auditor precisa de visão sistêmica. Ler nesta ordem:
1. `Docs/STATUS.md` (fase atual, perfil `Enxuto`/`Completo`, histórico recente);
2. Relatório mais recente em `Docs/auditorias/` (se existir — obrigatório em Re-auditoria);
3. `Docs/BRD.md` e `Docs/PRD.md` (ou dispensa formal), cobrindo escopo MVP, `RF-xx`, `RN-xx`, `FLX-xx`, `TEL-xx`, `CA-xx.x` BDD, `RNF-xx`, `PER-xx` e `RES-xx`;
4. `Docs/TRD.md` (stack, `ADR-xx`, `DIR-xx`, `COMP-xx`, `ENT-xx`, `INT-xx`, `RT-xx`, `SEC-xx`, `RSK-xx` e comandos de execução/build/test);
5. `Docs/PLANO_IMPLANTACAO.md` (Painel de Progresso, `TP-xx.x`, Seção 8 `LAP-xx`/`MEL-xx`, Seção 9 Marco do MVP e Seção 13 `CHANGELOG`/`ERR-xx`);
6. `README.md`, arquivos de configuração (`.env.example`, manifestos de dependências, lint/build, scripts) e mapeamento completo do código-fonte e da suíte de testes existente.

---

## 3. Ciclo Operacional Completo da Auditoria (6 Fases)

Toda sessão de `/auditoria-qa` segue rigorosamente as 6 fases abaixo:

```mermaid
flowchart TD
    Start["Entrada: /auditoria-qa"] --> Gate{"Pré-requisitos OK e Modo Definido?"}
    Gate -- "Não" --> Block["Bloquear e indicar skill prévia necessária"]
    Gate -- "Sim" --> A["Fase A: Leitura Abrangente + Plano de Auditoria (alinhar modo, escopo e UX viva)"]
    A --> ConfA{"Usuário validou Plano de Auditoria?"}
    ConfA -- "Ajustar" --> A
    ConfA -- "Sim" --> B["Fase B: Auditoria Documental vs. Produto Construído (DOC-xx)"]
    B --> C["Fase C: Revisão dos Testes do Dev + Criação/Incorporação de Novos Testes (TST-xx / BUG-xx, bugs reais ficam Red)"]
    C --> D["Fase D: Auditoria de Segurança (VUL-xx) + Auditoria de UX (Viva / Estática + Roteiro Guiado) (UX-xx)"]
    D --> E["Fase E: Consolidar Relatório em Docs/auditorias/ + Veredito Formal + MEL-xx + Plano Ordenado de Retorno + Atualizar STATUS.md"]
    E --> F["Fase F: Explicar Diagnóstico ao Usuário + Avisar do Relatório + Lembrar MEL-xx + Git Transparente"]
    F --> Next{"Veredito"}
    Next -- "Reprovado" --> Return["Usuário aciona fluxo na ordem indicada (Specs / Plano / Executar-Etapa) -> Re-auditoria"]
    Next -- "Aprovado / Com Ressalvas" --> Done["MVP Validado para Lançamento + Fila MEL-xx para v2+ -> /encerrar"]
```

### Fase A — Leitura Abrangente e Plano de Auditoria (Obrigatório antes de Criar Testes)
1. Executar a leitura abrangente (Seção 2.3) e inspecionar o estado real do repositório (estrutura, runner de testes, dependências, disponibilidade de execução da aplicação/browser para inspeção viva de UX).
2. Apresentar ao usuário um **Plano de Auditoria conciso** contendo:
   * **Modo detectado** (`Pós-MVP` / `Parcial` / `Re-auditoria` + relatório de referência, se houver) e **Perfil do projeto** (`Enxuto` / `Completo`);
   * **Escopo a auditar:** documentos, módulos/telas/endpoints, `ERR-xx`/`LAP-xx`/`MEL-xx` pendentes e suíte de testes existente;
   * **Estratégia de novos testes:** tipos de testes que o auditor pretende criar e incorporar ao projeto (lembrando que testes que provarem bugs reais ficarão ativos como `Red`);
   * **Estratégia de UX:** informar se será possível rodar/inspecionar a aplicação viva (navegador/preview/E2E) ou se será usada análise estática + roteiro guiado de UX;
   * **Dúvidas objetivas (se houver):** no máximo **4 perguntas por bloco** (ex.: credenciais de teste/ambiente local, definição de escopo em Auditoria Parcial ou prioridades específicas do usuário).
3. Aguardar confirmação explícita do usuário antes de criar arquivos de teste ou gravar o relatório.

### Fase B — Auditoria Documental vs. Produto Construído (`DOC-xx`)
1. Confrontar o produto real com todos os documentos aprovados:
   * **`BRD.md`:** objetivos, regras de negócio (`RN-xx`), exceções, perfis (`PER-xx`) e restrições (`RES-xx`) foram respeitados na prática?
   * **`PRD.md`** *(ou dispensa + Seção `8.4` do BRD)*: todos os `RF-xx` do recorte `MVP (Essencial)`, fluxos (`FLX-xx`), telas (`TEL-xx`), critérios `CA-xx.x` BDD (sucesso + erro) e `RNF-xx` observáveis foram atendidos? Houve *scope creep* não documentado?
   * **`TRD.md`:** stack, padrões (`DIR-xx`), arquitetura (`ADR-xx`, `COMP-xx`), entidades (`ENT-xx`), integrações (`INT-xx`), requisitos técnicos (`RT-xx`) e linha de base `SEC-xx` estão coerentes com o código real?
   * **`PLANO_IMPLANTACAO.md` e `README.md`:** `TP-xx.x` fechados, `ERR-xx` pendentes/enviados para Fase 3.3, `LAP-xx`/`MEL-xx` coerentes, e `README.md` contém instruções reais e atualizadas para rodar/testar o projeto?
2. Classificar cada divergência, lacuna ou contradição com ID **`DOC-xx`** e registrar **sugestões concretas de melhoria documental** (para tornar a documentação mais clara, fiel e útil na manutenção futura).

### Fase C — Revisão dos Testes do Desenvolvedor + Novos Testes de QA (`TST-xx` e `BUG-xx`)
1. **Auditoria crítica da suíte existente do desenvolvedor:**
   * Rodar a suíte atual completa, build e lint, registrando o resultado real de partida.
   * Avaliar a qualidade real dos testes existentes (não apenas se passam):
     * Há **testes viciados/superficiais** (mocks que escondem bugs reais, asserções fracas ou inexistentes, testes que apenas espelham a implementação)?
     * Os cenários negativos e exceções das `RN-xx` e `CA-xx.x` BDD estão realmente cobertos?
     * Há lacunas de integração entre camadas (ex.: UI ↔ API ↔ Banco/Persistência)?
   * Registrar achados de qualidade de testes como **`TST-xx`**.
2. **Criação e incorporação permanente de novos testes de QA:**
   * Seguindo as convenções de estrutura e o runner já definidos no `TRD.md`, criar novos testes que desafiem o produto de forma independente:
     * **Casos de borda e entradas inválidas:** campos vazios, nulos, limites máximos/mínimos, formatos malformados, caracteres especiais, duplicidades, permissões indevidas;
     * **Caminhos negativos e tratamento de erro:** falhas de integração, estados inesperados, mensagens amigáveis vs. quebra silenciosa;
     * **Regressão de incidentes anteriores:** cenários inspirados nos `ERR-xx` da Seção 13 do `PLANO_IMPLANTACAO.md`;
     * **Testes de segurança automatizáveis:** autorização, bloqueio de acesso indevido, sanitização/validação de entrada, ausência de vazamento de dados sensíveis em respostas;
     * **Testes de fluxo/UX/E2E** (quando o projeto possuir infraestrutura compatível).
   * **Regra Obrigatória para Testes que Comprovam Bugs Reais (`Red`):**
     * Executar todos os novos testes incorporados junto com a suíte existente.
     * Sempre que um novo teste falhar por causa de um **bug real no produto** (após o auditor confirmar que o erro não está no próprio teste!), **manter o teste incorporado, ativo e marcado/reportado explicitamente como `Red`** na suíte do projeto.
     * Vincular cada teste `Red` ao respectivo achado **`BUG-xx`** (ou `VUL-xx` / `UX-xx`), explicando em linguagem simples o que o teste tentou fazer, o que era esperado e o que o produto fez de errado.
     * Se o erro estiver na escrita do próprio teste de QA (falso positivo), corrigir o teste até refletir fielmente a especificação antes de registrar o resultado.

### Fase D — Auditoria Aprofundada de Segurança (`VUL-xx`) e Experiência do Usuário / UX (`UX-xx`)
1. **Auditoria de Segurança (`VUL-xx`):**
   * Avaliar sistematicamente o código, configurações, dependências e fluxos do produto (confrontando também os controles base `SEC-xx` do `Docs/TRD.md`):
     * **Autenticação, Sessão e Controle de Acesso (RBAC/IDOR):** rotas/ações protegidas, escalonamento de privilégio, acesso horizontal a dados de outro usuário;
     * **Validação de Entrada e Injeção:** SQL/NoSQL Injection, XSS, Command Injection, Path Traversal, SSRF, validação no backend (não apenas no frontend);
     * **Segredos e Dados Sensíveis:** chaves hardcoded, `.env` versionado, tokens em logs/URLs, exposição de PII/dados privados em respostas ou erros, conformidade básica de privacidade/LGPD quando aplicável;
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
1. **Consolidar todos os achados** (`DOC-xx`, `TST-xx`, `BUG-xx`, `VUL-xx`, `UX-xx`) e revisar os itens pré-existentes vindos da Fase 3.1/3.2 (`LAP-xx`, `ERR-xx` marcados para Fase 3.3/QA e `MEL-xx`).
2. **Atribuir o Veredito Formal** seguindo estritamente os critérios da Seção 4.2:
   * **`Aprovado para Lançamento`**
   * **`Aprovado com Ressalvas`**
   * **`Reprovado — Correção Obrigatória`**
3. **Organizar as Melhorias de Excelência e Versões Futuras (`MEL-xx` / `LAP-xx`):**
   * Reavaliar os `MEL-xx` e `LAP-xx` trazidos do `Docs/PLANO_IMPLANTACAO.md` e somar as novas sugestões de excelência do auditor (para produto e para documentos);
   * Priorizar por **Impacto × Esforço** e separar explicitamente o que pode ser opcional agora vs. o que deve ir para **implantação futura (`v2+`)**, sempre com aviso claro para o usuário avaliar esses itens no futuro.
4. **Montar o Plano Ordenado de Retorno ao Fluxo SDD (Caminho B — Híbrido):**
   Indicar ao usuário, passo a passo e na ordem exata de dependência, quais skills acionar para resolver os achados:
   * **Grupo 1 — Mudança de Regra de Negócio, Escopo, Fluxo/Tela ou Arquitetura (`DOC-xx` estrutural):**
     Acionar na sequência aplicável: `/spec-brd` → `/spec-prd` *(se não dispensado)* → `/spec-trd` → `/plano-implantacao` → `/executar-etapa` → `/auditoria-qa` *(Re-auditoria)*.
   * **Grupo 2 — Correções dentro das Specs Atuais que Exigem Ajuste no Plano** *(múltiplos achados estruturais, refatoração transversal, nova dependência/ordem ou necessidade de criar etapa formal de remediação `ETP-xx`)*:
     Acionar: `/plano-implantacao` *(para registrar a(s) etapa(s) de remediação vinculadas aos IDs da auditoria)* → `/executar-etapa` → `/auditoria-qa` *(Re-auditoria)*.
   * **Grupo 3 — Correções Pontuais que NÃO Exigem Ajuste no Plano** *(bug isolado, teste `Red` claro, correção pontual de segurança ou UX dentro das specs e etapas já previstas)*:
     Voltar diretamente para **`/executar-etapa`** informando os IDs do relatório de auditoria (`BUG-xx`, `VUL-xx`, `UX-xx`, `TST-xx`) para corrigir até todos os testes `Red` ficarem `Green` → depois acionar `/auditoria-qa` *(Re-auditoria)*.
   * **Grupo 4 — Melhorias de Excelência e Versões Futuras (`MEL-xx`):**
     Não misturar com correções do MVP; avaliar após aprovação do lançamento para abrir um novo ciclo estruturado (`v2+`) a partir do `/spec-brd` (ou `/spec-prd`/`/plano-implantacao`, conforme o porte).
5. **Gravar o relatório** em `Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md` (criando a pasta `Docs/auditorias/` se necessário).
6. **Atualizar `Docs/STATUS.md`:** registrar data/hora da auditoria, modo executado, link para o relatório criado, Veredito Formal, contagem de achados abertos/testes `Red` e o **próximo passo exato** na ordem recomendada.

### Fase F — Comunicação Transparente ao Usuário e Git Transparente
1. **Apresentar um Diagnóstico Claro e Humano no Chat:**
   * Informar explicitamente ao usuário que o relatório completo foi criado em `Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md` (com link clicável);
   * Explicar de forma acessível **o que está acontecendo com o produto** hoje (pontos fortes confirmados, erros/riscos descobertos, impacto real para o usuário final e lista dos novos testes incorporados — destacando os que ficaram `Red` por bugs reais);
   * Exibir o **Veredito Formal** e o **Mapa Ordenado de Próximas Etapas** (exatamente quais comandos `/...` rodar e em qual sequência);
   * Destacar a seção de **Melhorias Sugeridas (`MEL-xx`)** e **lembrar explicitamente o usuário de avaliá-las para futura implantação**.
2. **Git Transparente sob Consulta Prévia:**
   * Caso o projeto utilize Git, consultar o usuário antes de qualquer operação de versionamento apresentando **todos os detalhes**:
     * Branch atual e destino;
     * Lista completa de arquivos criados/alterados (novos arquivos de teste incorporados, `Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md` e `Docs/STATUS.md`);
     * Verificação explícita de ausência de `.env`, credenciais ou segredos reais;
     * **Aviso explícito caso existam testes `Red` intencionais** no commit (esclarecendo que representam bugs documentados para o próximo `/executar-etapa`, caso o usuário prefira commitar em branch de QA/correção ou aguardar a correção);
     * Mensagem completa do commit (título + corpo) e comandos Git exatos propostos.
   * Só executar após autorização explícita do usuário; nunca executar `git push` sem autorização expressa.
3. **Gestão de Sessão:** recomendar `/encerrar` para salvar o estado da auditoria e **abrir um chat novo e limpo** acionando diretamente a primeira skill da sequência indicada (ou voltar ao chat fixo `/init-projeto` para acompanhar o progresso geral / planejar a `v2+`).

---

## 4. Estrutura Obrigatória do Relatório (`Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md`)

Todo relatório gerado pela skill deve seguir a estrutura padronizada abaixo (disponibilizada como modelo sob demanda em `resources/template_relatorio_auditoria.md`):

### 4.1. Cabeçalho e 9 Seções do Relatório
* **Cabeçalho:** Nome do Projeto, Data/Hora, Perfil (`Enxuto` / `Completo`), Modo (`Auditoria Pós-MVP` / `Auditoria Parcial` / `Re-auditoria`), Escopo Auditado, Relatório Anterior (se Re-auditoria), **Veredito Formal** e Contagem Consolidada de Achados por Severidade.
* **Seção 1 — Resumo Executivo (Para o Usuário):** explicação clara, sem jargão desnecessário, do estado real do produto ("O que funciona bem", "O que está quebrado ou preocupante", "Impacto para o usuário final", "Resumo dos novos testes e testes `Red`" e "Decisão recomendada").
* **Seção 2 — Auditoria Documental vs. Produto (`DOC-xx`):** tabela de aderência (`BRD`, `PRD`, `TRD`, `PLANO_IMPLANTACAO`, Seção 13 `ERR-xx`, `README`), lacunas/contradições encontradas e melhorias sugeridas nos documentos.
* **Seção 3 — Auditoria de Testes e Novos Testes Incorporados (`TST-xx`):**
  * `3.1.` Diagnóstico da suíte criada pelo desenvolvedor (qualidade, cobertura real, anti-padrões);
  * `3.2.` Inventário dos novos testes criados e incorporados pelo QA (arquivo, cenário, vínculo `RN`/`CA`/`SEC`/`UX`, resultado `Green` ou **`Red — Bug Real`** e explicação clara de cada falha).
* **Seção 4 — Registro de Bugs e Erros Funcionais (`BUG-xx`):** ID, severidade, explicação em linguagem clara, passos para reproduzir, resultado esperado vs. atual, teste `Red` / evidência, origem (`RN-xx`/`CA-xx.x`) e sugestão de correção.
* **Seção 5 — Auditoria de Segurança (`VUL-xx`):** ID, categoria (OWASP/Dados/Auth/Config/Segredos/Deps), severidade, explicação do risco real, localização no código/configuração, evidência (sem expor segredos) e recomendação de mitigação.
* **Seção 6 — Auditoria de UX, Fluxos e Acessibilidade (`UX-xx`):** método utilizado (Aplicação Viva / Análise Estática / Misto), tabela de achados `UX-xx` (tela/fluxo, severidade, impacto no usuário final, melhoria sugerida) e **Roteiro Guiado de Validação de UX para o Usuário** (quando aplicável).
* **Seção 7 — Melhorias de Excelência e Fila para Versões Futuras (`MEL-xx` / `LAP-xx`):** consolidação dos `LAP-xx`, `ERR-xx` não bloqueantes e `MEL-xx` vindos do `PLANO_IMPLANTACAO.md` + novas sugestões do QA (produto e documentos), tabela priorizada (**Impacto × Esforço**) e **Lembrete Explícito ao Usuário** para avaliar esses itens visando implantação futura (`v2+`).
* **Seção 8 — Plano Ordenado de Retorno ao Fluxo SDD:** tabela e passo a passo exato dizendo **quais skills acionar, em qual ordem e quais IDs levar para cada uma**, separando **Obrigatório (antes do lançamento)** vs. **Opcional / Futuro (`MEL-xx`)**.
* **Seção 9 — Histórico de Evolução / Re-auditoria** *(preenchida em Re-auditorias)*: quadro comparativo dos IDs da auditoria anterior (`Corrigido e Validado`, `Ainda Aberto`, `Reaberto`, `Aceito com Ressalva`) e novos achados surgidos como efeito colateral.

### 4.2. Critérios Objetivos de Severidade e Veredito Formal

| Severidade | Definição Objetiva | Trava Lançamento? |
| :--- | :--- | :--- |
| **`Crítico`** | Falha de segurança explorável / vazamento de dados ou segredos, perda/corrupção de dados, quebra total de fluxo essencial do MVP ou travamento/crash em uso normal. | **Sim (Obrigatório corrigir)** |
| **`Alto`** | Violação relevante de `RN-xx`/`CA-xx.x` do MVP, bug funcional importante sem contorno razoável, risco sério de segurança, teste `Red` de funcionalidade central ou fricção de UX que impede o usuário de concluir uma tarefa principal. | **Sim (Obrigatório corrigir)** |
| **`Médio`** | Bug em caso de borda menos frequente, melhoria importante de clareza/UX ou acessibilidade não bloqueante, lacuna documental moderada ou endurecimento defensivo de segurança. | Não bloqueia sozinho (gera Ressalva se não corrigido) |
| **`Baixo`** | Polimento visual/textual (`LAP-xx`), pequeno ajuste documental, melhoria cosmética ou boa prática desejável. | Não bloqueia |

**Regra do Veredito Formal:**
1. **`Aprovado para Lançamento`:** `0` achados `Crítico`, `0` achados `Alto`, `0` testes `Red` pendentes, suíte completa + regressão + build/lint `Green` e sem pendências relevantes de segurança/UX.
2. **`Aprovado com Ressalvas`:** `0` achados `Crítico`, `0` achados `Alto`, suíte oficial `Green` (ou eventuais `Médio`/`Baixo` sem impacto bloqueante devidamente documentados e aceitos conscientemente pelo usuário), além de `LAP-xx`/`MEL-xx` registrados para futuro.
3. **`Reprovado — Correção Obrigatória`:** `1` ou mais achados `Crítico` ou `Alto` em qualquer pilar (`BUG-xx`, `VUL-xx`, `UX-xx`, `DOC-xx` bloqueante ou teste `Red` de requisito essencial).

---

## 5. Adaptação por Perfil (Enxuto vs. Completo)

Todos os **5 pilares** (Documentos, Revisão + Novos Testes com regra `Red`, Segurança, UX e Melhorias `MEL-xx`), a fronteira de **Auditor Puro**, o **Veredito Formal**, o **Plano Ordenado de Retorno** e o **Git Transparente** são **obrigatórios em ambos os perfis**. A adaptação ocorre na profundidade da auditoria:

| Dimensão | Perfil Enxuto | Perfil Completo |
| :--- | :--- | :--- |
| **Auditoria Documental (`DOC-xx`)** | Foco nos requisitos essenciais do MVP (`RF`/`RN`/`CA` centrais), aderência do `TRD` e `README` executável | Matriz completa de rastreabilidade (`RF`/`RN`/`FLX`/`TEL`/`CA` BDD/`RNF`/`RT`/`DIR`/`ADR`) + consistência integral da Seção 13 (`CHANGELOG`/`ERR-xx`) |
| **Novos Testes de QA (`TST-xx`)** | Fluxos críticos do MVP, principais casos negativos/borda e regressão de `ERR-xx` relevantes | Cobertura ampla de casos de borda, integração entre camadas, concorrência/idempotência (quando aplicável), segurança automatizada e E2E |
| **Auditoria de Segurança (`VUL-xx`)** | Checklist OWASP essencial (auth/acesso, validação de entrada, segredos/`.env`, exposição de erros e dados sensíveis) | Auditoria aprofundada (OWASP completo, controle de acesso granular, dependências, cabeçalhos/CORS, logs/auditoria, limites contra abuso e privacidade/LGPD) |
| **Auditoria de UX (`UX-xx`)** | Fluxos principais + mensagens de erro claras + responsividade básica + estados vazios/carregamento + acessibilidade essencial | Heurísticas completas de usabilidade, consistência com `TEL-xx`/`FLX-xx`, prevenção de erros, acessibilidade aprofundada (WCAG: semântica, teclado, contraste, ARIA) e roteiro guiado detalhado |
| **Melhorias Futuras (`MEL-xx`)** | Lista enxuta e priorizada (Impacto × Esforço) pronta para avaliação futura | Roadmap priorizado de excelência (produto, arquitetura, testes e documentação) pronto para abrir o próximo ciclo (`v2+`) |

---

## 6. Integração e Sincronização com as Demais Etapas do SDD

Como a Fase 3.3 foi unificada e renomeada de `revisao-seguranca-ux` para **`auditoria-qa`** com suporte ao **Caminho B (Híbrido)** de retorno:
* **`fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md`** e **`especificacao_template_e_skills.md`**: atualizar a nomenclatura e descrição da Fase 3.3 para `auditoria-qa` (Auditoria de QA, Testes, Segurança e UX).
* **`especificacao_plano_implantacao.md` / `Template/.agents/skills/plano-implantacao/`**: apontar a transição pós-MVP e o encaminhamento de `LAP-xx`/`MEL-xx`/`ERR-xx` para **`auditoria-qa`** (e suportar a criação de etapas corretivas de remediação quando o relatório de auditoria recomendar ajuste no plano).
* **`especificacao_executar_etapa.md` / `Template/.agents/skills/executar-etapa/`**: apontar a transição pós-MVP para **`auditoria-qa`** e aceitar explicitamente a execução de **correções pontuais oriundas de relatório em `Docs/auditorias/`** (quando não exigirem alteração no plano, levando os testes `Red` do QA até `Green` e mantendo o Micro-Plano + regressão + Git transparente).

---

## 7. Critérios de Qualidade da Skill (`Template/.agents/skills/auditoria-qa/`)

Antes de considerar a skill pronta dentro de `Template/`:
- [ ] `Template/.agents/skills/auditoria-qa/SKILL.md` possui *frontmatter* YAML com `name: auditoria-qa` e `description:` em **linha única** (compatível com descoberta nativa no menu `/`).
- [ ] O `SKILL.md` permanece enxuto (divulgação progressiva), delegando o modelo completo do relatório para `resources/template_relatorio_auditoria.md` e os modelos de interação (Plano de Auditoria, Diagnóstico ao Usuário, Roteiro Guiado de UX e Proposta Transparente de Commit Git) para `resources/modelos_interacao_auditoria.md`.
- [ ] Todo o conteúdo dentro de `Template/.agents/skills/auditoria-qa/` é **100% genérico** (zero referências a `Documentos/` ou a este repositório).
- [ ] A skill aplica rigorosamente a fronteira de **Auditor Puro** (nunca edita código de produção nem documentos de especificação diretamente; incorpora novos testes deixando bugs reais como `Red`; grava relatório em `Docs/auditorias/` e atualiza `Docs/STATUS.md`).
- [ ] A skill implementa os 3 modos (`Pós-MVP`, `Parcial`, `Re-auditoria`), o **Veredito Formal** em 3 níveis, o **Caminho B (Híbrido)** de retorno ordenado ao fluxo, o lembrete explícito sobre `MEL-xx` e o **Git Transparente sob consulta prévia**.
- [ ] As diretrizes de segurança de skills são integralmente respeitadas (sem envio de segredos, sem comandos destrutivos sem autorização, respeito rígido às fronteiras do SDD).
