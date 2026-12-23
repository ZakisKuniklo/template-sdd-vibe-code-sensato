# Plano de Implantação: [Nome do Projeto]

* **Versão:** 1.0
* **Data:** YYYY-MM-DD
* **Origem:** Projeto Novo | Projeto Convertido (*Brownfield*)
* **Perfil do Projeto:** Enxuto | Completo
* **Pasta do Repositório / Código-Fonte:** `./<nome-do-repositorio>/` *(conforme `Docs/TRD.md`)*
* **Referências:** [BRD.md](./BRD.md) (v1.0) | [PRD.md](./PRD.md) (v1.0 ou Dispensado conforme Seções 8.4 e 13 do BRD) | [TRD.md](./TRD.md) (v1.0)
* **Outros Documentos Analisados:** [listar arquivos adicionais lidos, ex.: `Docs/CONTEXTO_CONVERSAO.md`, relatório em `Docs/auditorias/`, ou "Nenhum"]
* **Abordagem de Testes Preliminares:** Modo A — Documental Acionável | Modo B — Híbrido / TDD Prévio (Stubs no início de cada etapa após ETP-00 | Stubs gerados após aprovação)
* **Status:** Em Revisão | Aprovado | Em Execução | MVP Concluído

---

## 1. Visão Geral da Estratégia de Implantação
<!-- [Obrigatória] -->
* **Estratégia de Fatiamento:** Fundação executável (`ETP-00`) *(ou `Baseline (Já Implementado)` + caracterização em projetos convertidos)* seguida por fatias verticais de **mínimo funcional** cobrindo 100% do `MVP (Essencial)` *(ou onda `v2+` / remediação pós-auditoria)*.
* **Isolamento do Código-Fonte e Git:** todo código, testes, manifestos, `.gitignore`, `.env.example` e `README.md` técnico residem em `./<nome-do-repositorio>/`, com `git init` isolado da documentação SDD (`Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`) *(ou conforme estratégia não-destrutiva do `TRD.md` em projetos convertidos legados)*.
* **Natureza Iterativa Focada no MVP:** cada etapa opera em ciclos iterativos de **produzir → testar → validar → ajustar** focados em entregar o **MVP funcional**. Bugs e falhas nos critérios do MVP entram em `Em Ajuste` na própria etapa até aprovação.
* **Política de Lapidações e Melhorias Futuras:** ajustes pequenos não-bloqueantes são anotados em `LAP-xx` (Seção 8) sem frear o MVP; **ajustes grandes e melhorias para versões futuras (`MEL-xx`) não são implementados durante o MVP e passarão pelo QA primeiramente** antes de entrar em planejamento de novas versões.
* **Dimensionamento e Gestão de Contexto:** cada etapa foi dimensionada para caber em uma sessão focada de `/executar-etapa`, recomendando `/encerrar` e a abertura de um chat novo e limpo com `/executar-etapa` após a aprovação de cada etapa (usando `/retomar` apenas ao continuar a mesma etapa em outro chat; consulte `/init-projeto` como Torre de Controle).
* **Estratégia de Testes Preliminares Escolhida:** [Resumo objetivo da opção Modo A ou Modo B escolhida pelo usuário e regra operacional aplicável ao estado atual de `./<nome-do-repositorio>/`.]

---

## 2. Mapa Geral das Etapas e Painel de Progresso (Documento Vivo)
<!-- [Obrigatória] Atualizado ao final de cada etapa ou iteração de ajuste na Fase 3.2 — nenhuma etapa pode iniciar antes de a predecessora estar com status Aprovada ou Baseline (Já Implementado). -->

| ID | Etapa | Objetivo (Mínimo Funcional) | Dependências | Escopo Principal | Status | Testes Preliminares | Aprovação do Usuário |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| ETP-00 | Fundação e Esqueleto *(ou Baseline / Caracterização)* | Pasta `./<nome-do-repositorio>/`, Git isolado, runner de testes e smoke test rodando | — | Setup / `DIR-xx` *(ou `Baseline`)* | Pendente | Pendente | Pendente |
| ETP-01 | [Nome da Fatia 1] | [Resumo do mínimo funcional] | ETP-00 | `RF-01`, `RN-01`, `TEL-01` | Pendente | Pendente | Pendente |
| ETP-02 | [Nome da Fatia 2] | [Resumo do mínimo funcional] | ETP-01 | `RF-02`, `RN-02`, `TEL-02` | Pendente | Pendente | Pendente |

*(Legenda de Status: `Baseline (Já Implementado)` | `Pendente` | `Em Execução` | `Aguardando Validação` | `Em Ajuste` | `Aprovada`)*

### Diagrama de Dependências entre Etapas
<!-- [Completo — opcional no Enxuto] -->
```mermaid
flowchart LR
    E0["ETP-00: Fundação"] --> E1["ETP-01: Fatia Núcleo"]
    E1 --> E2["ETP-02: Fatia Seguinte"]
    E2 --> F33["Fase 3.3: Auditoria QA, Segurança e UX"]
```

---

## 3. Detalhamento das Etapas e Testes Preliminares
<!-- [Obrigatória] Repetir o bloco estruturado abaixo para ETP-00 e cada etapa ETP-01..ETP-NN. -->

### ETP-00: Fundação e Esqueleto Executável *(ou Estabilização / Caracterização de Baseline em Projetos Convertidos)*
* **Objetivo (Mínimo Funcional):** preparar a pasta dedicada `./<nome-do-repositorio>/` segundo o `Docs/TRD.md`, inicializar `git init` isolado lá dentro (ignorando `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md` e `CLAUDE.md` — ou aplicar a estratégia não-destrutiva do TRD se convertido), configurar dependências, `.gitignore`, `.env.example`, `README.md` técnico, lint/build e runner de testes *(ou testes de caracterização/regressão sobre o `Baseline`, se convertido)*, validando que o projeto sobe sem erros.
* **Dependências:** nenhuma (`BRD`, `PRD` [quando aplicável] e `TRD` aprovados).
* **Escopo Técnico Coberto:** pasta `./<nome-do-repositorio>/`, isolamento do Git, estrutura de pastas, configurações de stack (`ADR-xx`), diretrizes de base (`DIR-xx`), configuração inicial de persistência/migrações (se aplicável).
* **Fora de Escopo nesta Etapa:** telas de negócio, regras `RN-xx` finais e polimento visual.
* **Entregáveis Técnicos:**
  * Pasta `./<nome-do-repositorio>/` com estrutura de diretórios, `.gitignore`, `README.md` técnico e arquivos de configuração conforme `Docs/TRD.md`;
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
  1. Entrar em `./<nome-do-repositorio>/` e executar o comando local documentado no `Docs/TRD.md` (instalar dependências e iniciar aplicação/CLI).
  2. Acessar a rota/tela inicial ou comando base e confirmar resposta limpa sem erros.
  3. Executar o comando de testes e (se usar Git) verificar `git status` confirmando isolamento da documentação SDD.
* **Critério de Aprovação da Etapa:** todos os `TP-00.x` passando + aprovação explícita do usuário.
* **Registro de Execução (preenchido na Fase 3.2):**
  * *Data / Iterações de Ajuste / Arquivos e Evidências dos Testes:* [a preencher]
  * *Aprovado por:* [a preencher]
  * *Observações / Itens enviados para `LAP-xx`, `MEL-xx` (QA) ou `ERR-xx`:* [a preencher]

---

### ETP-01: [Nome Descritivo da Fatia Funcional]
* **Objetivo (Mínimo Funcional):** [Descrever em 1–2 frases o que o usuário conseguirá fazer de ponta a ponta ao final desta etapa.]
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

## 4. Preparação de Ambiente, Dados de Teste e Mocks
<!-- [Obrigatória se houver persistência ou integrações — omitir se não aplicável] -->
* **Massa de Dados / Seed Inicial:** [Usuários de teste por `PER-xx`, registros fictícios e comando para popular/resetar ambiente de teste.]
* **Estratégia para Integrações Externas:** [Quais `INT-xx` usam mock/stub controlado inicialmente vs. ambiente sandbox real, e em qual etapa ocorre a integração real.]

---

## 5. Governança da Fase 3.2 (Iterações do MVP, Melhorias, Git e Contexto)
<!-- [Obrigatória — concisa no Enxuto / detalhada no Completo] -->
* **Ciclo Iterativo Focado no MVP:** cada etapa segue `Em Execução` → `Aguardando Validação` → (`Em Ajuste`, se houver falha no mínimo funcional, quantas vezes forem necessárias) → `Aprovada`. O objetivo da iteração de produzir e testar é concluir o **MVP funcional**.
* **Gate Obrigatório entre Etapas:** nunca iniciar a etapa seguinte sem: (1) testes preliminares + regressão passando; (2) validação manual e "De acordo" explícito do usuário; (3) atualização deste documento e de `Docs/STATUS.md`.
* **Gestão de Contexto:** ao aprovar cada etapa, recomenda-se executar `/encerrar` e iniciar a próxima etapa em um chat novo e limpo com `/executar-etapa` (usando `/retomar` apenas se precisar continuar a mesma etapa em outro chat; consulte o chat fixo `/init-projeto` para acompanhar o progresso geral).
* **Estratégia de Versionamento (Git):** repositório isolado em `./<nome-do-repositorio>/` (ignorando `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md` — ou estratégia não-destrutiva do TRD se convertido); disciplina: [Commit por etapa aprovada | Branch por etapa | Não utiliza Git]; **Git sempre transparente sob consulta prévia** (informar branch, merge, arquivos alterados, ausência de segredos, mensagem completa e comandos exatos antes de commitar).
* **Triagem de Solicitações de Melhoria e Desvios durante a Implantação:**
  * *Bug / falha no mínimo funcional da etapa:* corrige imediatamente (`Em Ajuste`) antes da aprovação.
  * *Lapidação pequena não-bloqueante (`LAP-xx`):* registra na Seção 8 para iteração de lapidação / Fase 3.3 sem atrasar o MVP.
  * *Ajuste grande / melhoria para versões futuras (`MEL-xx`):* registra na Seção 8 e Seção 10 — **passará pelo QA primeiramente** (avaliação de qualidade, impacto, critérios de aceite e sincronização com `BRD`/`PRD`/`TRD`) antes de entrar em planejamento/desenvolvimento futuro.
  * *Mudança excepcional de regra/arquitetura do MVP:* exige avaliação de impacto/QA e atualização sincronizada de `BRD`/`PRD`/`TRD` com aval explícito do usuário antes de alterar o plano.

---

## 6. Matriz de Cobertura do MVP
<!-- [Completo — omitir no Enxuto] Garante que 100% do escopo MVP (Essencial) está alocado em etapas. -->

| Origem (`RF` / `RN` / `TEL` / `CA` / `RT`) | Etapa Alocada | Testes Preliminares (`TP-xx.x`) |
| :--- | :--- | :--- |
| RF-01 / RN-01 / TEL-01 / CA-01.1 | ETP-01 | TP-01.1, TP-01.2, TP-01.3 |

---

## 7. Riscos de Implantação e Mitigações
<!-- [Completo — omitir no Enxuto] -->
| ID | Risco Técnico / Operacional | Etapa(s) Afetada(s) | Probabilidade / Impacto | Plano de Mitigação / Contingência |
| :--- | :--- | :--- | :--- | :--- |
| RSK-01 | ... | ETP-xx | Média / Alta | ... |

---

## 8. Registro Vivo de Lapidações e Solicitações de Melhoria (`LAP-xx` / `MEL-xx`)
<!-- [Obrigatória] Tabela viva para: (a) LAP-xx — lapidações pequenas não-bloqueantes do MVP; e (b) MEL-xx — ajustes grandes e melhorias para versões futuras que devem passar pelo QA primeiramente. -->

| ID | Etapa de Origem | Descrição da Lapidação / Melhoria | Tipo (`LAP` Pequena / `MEL` Grande) | Portão de QA / Impacto em Docs | Destino (Iteração Lapidação / Fase 3.3 / Versão Futura após QA) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| LAP-01 | *(A preencher durante a Fase 3.2)* | — | — | Não aplicável / Passar pelo QA primeiro | — | — |

---

## 9. Marco de Encerramento do MVP e Passagem para a Fase 3.3
<!-- [Obrigatória] -->
O MVP funcional será considerado concluído — liberando a execução da **Fase 3.3 (`auditoria-qa`)** — quando todos os critérios abaixo forem atendidos:
- [ ] Todas as etapas `ETP-00` a `ETP-NN` estão com status `Aprovada`.
- [ ] Todos os testes preliminares (`TP-xx.x`) de todas as etapas executam em conjunto (suite completa de regressão) com 100% de sucesso.
- [ ] Todos os fluxos ponta a ponta do `MVP (Essencial)` foram validados pelo usuário em ambiente de execução real.
- [ ] A Seção 8 foi revisada com o usuário: itens `LAP-xx` classificados para lapidação/Fase 3.3 e itens `MEL-xx` grandes confirmados na fila de **QA para versões futuras**.
- [ ] A Seção 13 (`CHANGELOG` e Registro de Erros `ERR-xx`) está atualizada e eventuais erros pendentes de ajuste futuro foram encaminhados (Fase 3.3 ou fila de QA).

---

## 10. Backlog Pós-MVP e Melhorias para Versões Futuras (Passam pelo QA Primeiramente)
<!-- [Obrigatória se houver itens Pós-MVP no PRD/BRD ou MEL-xx — omitir apenas se não houver nenhum item] Todos os itens grandes ou evoluções desta lista passarão pelo QA primeiramente antes de originar novas etapas de implantação. -->

| Origem (`RF` / `OBJ` / `RNF` / `MEL`) | Item / Melhoria Futura | Portão Obrigatório | Observação para Versões Futuras |
| :--- | :--- | :--- | :--- |
| RF-xx | ... | Passar pelo QA primeiro | ... |

---

## 11. Pendências de Planejamento em Aberto (`PEN-xx`)
<!-- [Obrigatória se houver itens — omitir se vazia] Itens marcados como Bloqueante impedem a aprovação final do Plano de Implantação. -->
| ID | Pendência `[A validar]` | Criticidade (Bloqueante / Não Bloqueante) | Responsável | Etapa Impactada |
| :--- | :--- | :--- | :--- | :--- |
| PEN-01 | ... | Bloqueante | ... | ETP-xx |

---

## 12. Aprovação e Encaminhamento
<!-- [Obrigatória] -->
* **Aprovado por:** [Usuário] em YYYY-MM-DD
* **Sincronização com BRD/PRD/TRD:** Sem alterações necessárias | `Docs/TRD.md` (e/ou `PRD.md`/`BRD.md`) atualizado em YYYY-MM-DD
* **Fechamento de Conversão (`Docs/CONTEXTO_CONVERSAO.md`):** Não aplicável (Projeto Novo) | Todas as `CONV-xx` de `/plano-implantacao` resolvidas e módulos `Baseline` validados em YYYY-MM-DD
* **Ação de Stubs de Teste (Modo B):** Não aplicável (Modo A) | Stubs gerados após aprovação em `./<nome-do-repositorio>/[caminho]` | Repositório sem runner — stubs serão gerados no início de cada etapa após `ETP-00` (*Red → Green*)
* **Próxima etapa:** Abrir chat novo e limpo acionando `/executar-etapa` para a primeira etapa pendente (`ETP-00` ou `ETP-01` — Fase 3.2)

---

## 13. CHANGELOG da Implantação e Registro de Erros/Incidentes (`ERR-xx`)
<!-- [Obrigatória — preenchida continuamente durante a Fase 3.2] -->

### 13.1. CHANGELOG da Implantação
| Data | Etapa / Iteração | Tipo (`Fundação` / `Entrega` / `Ajuste` / `Sincronização`) | Resumo das Alterações (Arquivos / Entregas) | Commit / Branch | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| YYYY-MM-DD | *(A preencher durante a Fase 3.2)* | — | — | — | — |

### 13.2. Registro de Erros e Incidentes durante a Implantação (`ERR-xx`)
| ID | Etapa / Data | Descrição do Erro / Sintoma | Causa Raiz | Ação / Correção Aplicada | Impacto / Ajuste Futuro (`Nenhum` / `Fase 3.3` / `QA` / `Próxima Etapa`) | Status (`Resolvido` / `Monitorar` / `Pendente Ajuste Futuro` / `Enviado para Fase 3.3` / `Enviado para QA`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| ERR-01 | *(A preencher durante a Fase 3.2)* | — | — | — | — | — |
