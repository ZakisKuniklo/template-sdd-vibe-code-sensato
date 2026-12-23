# Relatório de Auditoria de QA, Segurança e UX — <Nome do Projeto>

* **Data / Hora:** YYYY-MM-DD HH:MM
* **Origem do Projeto:** Greenfield (Novo) | Convertido (Brownfield — `/convert-projeto`)
* **Perfil do Projeto:** Enxuto | Completo
* **Modo da Auditoria:** Auditoria Completa Pós-MVP | Auditoria Parcial / Intermediária | Auditoria de Baseline (Projeto Convertido) | Re-auditoria de Validação
* **Repositório da Aplicação:** `./<nome-do-repositorio>/` *(ou raiz conforme estratégia não-destrutiva registrada em `Docs/TRD.md`)*
* **Escopo Auditado:** `<ex.: MVP Completo (ETP-00..ETP-NN) | Recorte ETP-00..ETP-03 | Baseline em produção (Módulos Ignorados: <lista ou Nenhum>) | Revalidação da auditoria YYYY-MM-DD_HHMM>`
* **Relatório Anterior (se Re-auditoria):** `[YYYY-MM-DD_HHMM_auditoria_qa.md](./YYYY-MM-DD_HHMM_auditoria_qa.md)` *(ou N/A)*
* **Veredito Formal:** **`Aprovado para Lançamento`** | **`Aprovado com Ressalvas`** | **`Reprovado — Correção Obrigatória`**

### Painel Quantitativo de Achados

| Pilar / Categoria | Crítico | Alto | Médio | Baixo | Total |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Documentação vs. Produto (`DOC-xx`) | 0 | 0 | 0 | 0 | 0 |
| Qualidade de Testes (`TST-xx`) | 0 | 0 | 0 | 0 | 0 |
| Bugs e Erros Funcionais (`BUG-xx`) | 0 | 0 | 0 | 0 | 0 |
| Segurança (`VUL-xx`) | 0 | 0 | 0 | 0 | 0 |
| UX e Acessibilidade (`UX-xx`) | 0 | 0 | 0 | 0 | 0 |
| **Total de Achados** | **0** | **0** | **0** | **0** | **0** |

* **Testes do Desenvolvedor (linha de base em `./<nome-do-repositorio>/`):** `<N/N passando | detalhes>`
* **Novos Testes Incorporados pelo QA (em `./<nome-do-repositorio>/`):** `<Total>` (`<N> Green`, **`<M> Red — Bug Real`**)
* **Build / Lint / Typecheck:** `<Passando | Falhando + resumo>`
* **Isolamento SDD ↔ Git da Aplicação:** `<OK — zero Docs/.agents/AGENTS.md/.env no Git da aplicação | Falha registrada em DOC-xx/VUL-xx>`

---

## 1. Resumo Executivo (Para o Usuário)

* **O que está funcionando bem:**
  * `<Explicação clara em linguagem acessível sobre fluxos, regras e qualidades confirmadas no produto>`
* **O que está acontecendo de errado ou preocupante:**
  * `<Explicação direta, sem jargão desnecessário, dos principais erros, riscos de segurança ou fricções de UX descobertos e o impacto real para o usuário final>`
* **Novos testes incorporados e testes `Red`:**
  * `<Explicar quantos testes novos foram adicionados em ./<nome-do-repositorio>/ e o que cada teste Red comprova na prática>`
* **Veredito e recomendação imediata:**
  * `<Justificativa objetiva do Veredito Formal e qual ação executar primeiro em um chat novo>`

---

## 2. Auditoria Documental vs. Produto Construído (`DOC-xx`)

### 2.1. Aderência Geral dos Artefatos

| Documento | Status Verificado | Aderência ao Produto Real | Observações Principais |
| :--- | :--- | :--- | :--- |
| `Docs/BRD.md` | Aprovado | Alta / Média / Baixa | `<RF/RN/PER/RES atendidos ou divergentes>` |
| `Docs/PRD.md` *(ou Dispensa)* | Aprovado / Dispensado | Alta / Média / Baixa | `<FLX/TEL/CA BDD/RNF atendidos ou lacunas>` |
| `Docs/TRD.md` | Aprovado | Alta / Média / Baixa | `<Stack/ADR/DIR/ENT/INT/SEC e isolamento ./<nome-do-repositorio>/ aderentes?>` |
| `Docs/PLANO_IMPLANTACAO.md` *(ou N/A em Baseline)* | `<Status / N/A>` | Alta / Média / Baixa / N/A | `<TP-xx.x, TP-00.3, Seção 8 LAP/MEL e Seção 13 ERR-xx>` |
| `./<nome-do-repositorio>/README.md` | `<Existente/Desatualizado>` | Alta / Média / Baixa | `<Instruções reais de execução e teste funcionam?>` |
| `Docs/CONTEXTO_CONVERSAO.md` *(se convertido)* | `<Concluído / N/A>` | Alta / Média / Baixa / N/A | `<Estágio, Módulos Ignorados, Seção 2 Confiabilidade, Seções 7 e 8>` |

### 2.2. Achados Documentais e Melhorias Sugeridas (`DOC-xx`)

| ID | Severidade | Documento / Seção | Divergência, Lacuna ou Sugestão de Melhoria | Skill de Destino |
| :--- | :--- | :--- | :--- | :--- |
| `DOC-01` | Médio | `<ex.: Docs/TRD.md §4>` | `<Descrição clara da divergência ou melhoria recomendada>` | `<ex.: /spec-trd>` |

### 2.3. Fechamento de Conversão (`CONV-xx` e Alertas da Seção 7) *(preencher somente em projetos convertidos — omitir se Greenfield)*

| ID / Alerta | Origem (`CONTEXTO_CONVERSAO.md`) | Resultado da Verificação QA | Vínculo / Destino (`BUG-xx`/`VUL-xx`/`TST-xx`/`DOC-xx` ou `Resolvido`) |
| :--- | :--- | :--- | :--- |
| `CONV-xx` | Seção 8 (`/auditoria-qa`) | `<Evidência concreta validada no produto/testes>` | `<Resolvido / BUG-xx / VUL-xx / DOC-xx>` |
| Alerta §7 | Seção 7 (Varredura) | `<Confirmado ou descartado com evidência>` | `<VUL-xx / TST-xx / Descartado>` |

---

## 3. Revisão dos Testes do Desenvolvedor e Novos Testes Incorporados (`TST-xx`)

### 3.1. Diagnóstico Crítico da Suíte do Desenvolvedor
* **Pontos fortes:** `<cobertura útil encontrada>`
* **Lacunas e anti-padrões identificados (`TST-xx`):**

| ID | Severidade | Arquivo / Escopo (`./<nome-do-repositorio>/...`) | Diagnóstico (ex.: mock excessivo, falta de caso negativo/borda) | Recomendação |
| :--- | :--- | :--- | :--- | :--- |
| `TST-01` | Médio | `<./<nome-do-repositorio>/tests/...>` | `<Explicação objetiva da fraqueza do teste>` | `<Ação aplicada pelo QA ou recomendada>` |

### 3.2. Inventário de Novos Testes Criados e Incorporados pelo QA

> **Regra de Contrato `Red`:** Testes marcados como **`Red — Bug Real`** foram incorporados em `./<nome-do-repositorio>/` e mantidos ativos na suíte oficial para comprovar objetivamente o defeito e guiar a correção até ficarem `Green` (o `/executar-etapa` não pode alterá-los ou pulá-los silenciosamente).

| Arquivo de Teste Incorporado (`./<nome-do-repositorio>/...`) | Cenário Testado | Origem (`RN`/`CA`/`SEC`/`VUL`/`UX`/`ERR`/`CONV`) | Resultado | Vínculo / Explicação |
| :--- | :--- | :--- | :--- | :--- |
| `<./<nome-do-repositorio>/tests/qa_...>` | `<Descrição do cenário>` | `<ex.: RN-02 / CA-03.2>` | **`Red — Bug Real`** / `Green` | `<ex.: Prova BUG-01 — sistema aceitou valor negativo>` |

---

## 4. Registro Consolidado de Bugs e Erros Funcionais (`BUG-xx`)

*(Se não houver bugs funcionais, registrar explicitamente: "Nenhum bug funcional identificado nesta auditoria.")*

### `BUG-01` — `<Título curto e descritivo>` `[Severidade: Crítico | Alto | Médio | Baixo]`
* **O que está acontecendo (explicação para o usuário):** `<Explicação clara do sintoma e impacto real>`
* **Origem / Requisito violado:** `<ex.: RN-02, CA-01.2, Baseline ou Caso de Borda>`
* **Passos para reproduzir:**
  1. `<Passo 1>`
  2. `<Passo 2>`
* **Resultado esperado:** `<Comportamento correto segundo a especificação>`
* **Resultado atual:** `<O que o produto fez de errado>`
* **Evidência / Teste `Red`:** `<./<nome-do-repositorio>/tests/... :: nome_do_teste + trecho do erro>`
* **Recomendação de correção:** `<Orientação clara sem alterar código diretamente>`

---

## 5. Auditoria de Segurança (`VUL-xx`)

### 5.1. Verificação dos Controles Essenciais (e Linha de Base `SEC-xx` do `TRD.md`)

| Dimensão de Segurança | Situação | Observação |
| :--- | :--- | :--- |
| Autenticação, Sessão e Controle de Acesso (RBAC / IDOR) | OK / Atenção / Falha / N/A | `<Resumo>` |
| Validação de Entrada e Proteção contra Injeção (SQL/XSS/Path/Cmd) | OK / Atenção / Falha / N/A | `<Resumo>` |
| Gestão de Segredos, `.env`, Isolamento Git SDD ↔ App e Dados Sensíveis (LGPD) | OK / Atenção / Falha / N/A | `<Resumo — nunca colar valores reais>` |
| Tratamento de Erros, Logs e Exposição de Detalhes Internos | OK / Atenção / Falha / N/A | `<Resumo>` |
| Dependências, CORS, Cabeçalhos e Limites contra Abuso | OK / Atenção / Falha / N/A | `<Resumo>` |

### 5.2. Achados e Vulnerabilidades de Segurança (`VUL-xx`)

| ID | Severidade | Categoria | Localização (`./<nome-do-repositorio>/...`) | Explicação do Risco (Linguagem Clara) | Recomendação de Mitigação |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `VUL-01` | Alto | `<ex.: Controle de Acesso>` | `<arquivo:linha ou rota>` | `<O que um atacante ou erro pode causar>` | `<Como corrigir com segurança>` |

---

## 6. Auditoria de UX, Fluxos e Acessibilidade (`UX-xx`)

* **Método de Avaliação Utilizado:** Aplicação Viva (Browser/Preview/E2E) | Análise Estática + Roteiro Guiado | Misto
* **Resumo da Experiência do Usuário Final:** `<Avaliação objetiva de clareza, fluidez, feedbacks, estados de erro/vazio/carregamento, responsividade e acessibilidade>`

### 6.1. Achados de UX e Acessibilidade (`UX-xx`)

| ID | Severidade | Tela / Fluxo (`TEL-xx` / `FLX-xx`) | Problema Observado e Impacto no Usuário Final | Melhoria Recomendada |
| :--- | :--- | :--- | :--- | :--- |
| `UX-01` | Médio | `<ex.: TEL-02 / Cadastro>` | `<Explicação prática da fricção ou barreira de acessibilidade>` | `<Ajuste claro de UX/texto/acessibilidade>` |

### 6.2. Roteiro Guiado de Validação de UX para o Usuário *(quando aplicável)*
*(Incluir passos objetivos para o usuário inspecionar visualmente layout, responsividade, contraste, navegação por teclado e clareza dos textos caso a inspeção viva não tenha coberto tudo.)*
1. **Fluxo `<Nome>`:** `<O que abrir, o que testar e o que observar>`.

---

## 7. Melhorias de Excelência e Fila para Versões Futuras (`MEL-xx` / `LAP-xx`)

> **Lembrete Importante ao Usuário:** Os itens abaixo **não devem ser misturados** com as correções obrigatórias do MVP/`Baseline` atual sem sua autorização explícita. **Avalie esta lista ao final da validação** para decidir quais melhorias priorizar na implantação de versões futuras (`v2+`).

### 7.1. Reavaliação de `LAP-xx` e `ERR-xx` Pendentes do `Docs/PLANO_IMPLANTACAO.md` *(ou N/A em Auditoria de Baseline sem plano)*

| ID Original | Origem | Avaliação do Auditor QA | Destino Recomendado |
| :--- | :--- | :--- | :--- |
| `<ex.: LAP-01 / ERR-02>` | Plano Seção 8 / 13 | `<Análise prática de valor/risco>` | `<Manter para polimento / Promover para correção / Versão futura>` |

### 7.2. Melhorias Sugeridas para Excelência do Produto e Documentos (`MEL-xx`)

| ID | Tipo (Produto / Documento / Testes / UX / Segurança) | Origem (Plano / Novo QA) | Descrição da Melhoria e Benefício | Impacto | Esforço | Recomendação |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| `MEL-01` | Produto | Plano / Novo QA | `<Descrição clara e benefício para o usuário/projeto>` | Alto | Médio | Avaliar para `v2+` |

---

## 8. Plano Ordenado de Retorno ao Fluxo SDD (Próximas Etapas em Chats Novos)

> Abra um **chat novo e limpo** para cada etapa abaixo, seguindo a sequência exata para corrigir os achados sem quebrar a rastreabilidade do SDD.

### 8.1. Ações Obrigatórias Antes do Lançamento *(quando Veredito = Reprovado)*

| Ordem | Skill / Etapa (Chat Novo) | Por que Acionar | IDs a Levar como Referência | Critério de Saída |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `<ex.: /spec-brd, /spec-prd ou /spec-trd — somente se houver DOC-xx estrutural>` | `<Alinhar regra/contrato antes de codificar>` | `<DOC-xx>` | `<Documento atualizado e aprovado>` |
| 2 | `<ex.: /plano-implantacao — OBRIGATÓRIO se Auditoria de Baseline sem plano, ou se exigir ajuste/etapa de remediação no plano>` | `<Criar/organizar etapas corretivas no plano>` | `<BUG-xx, VUL-xx, UX-xx>` | `<Etapa(s) corretiva(s) aprovada(s)>` |
| 3 | **`/executar-etapa`** *(direto via **Modelo 1B** se correção pontual com plano já existente, ou após o Passo 2)* | `<Corrigir bugs/segurança/UX em ./<nome-do-repositorio>/ e deixar testes Red em Green>` | `<BUG-xx, VUL-xx, UX-xx, TST-xx + caminhos dos testes Red>` | `<Todos os testes Red -> Green + regressão + build/lint>` |
| 4 | **`/auditoria-qa`** *(Modo: Re-auditoria de Validação)* | `<Validar correções, regressão e emitir novo veredito>` | `<Este relatório>` | **`Aprovado para Lançamento`** ou **`Aprovado com Ressalvas`** |

### 8.2. Ações Opcionais / Evolução Futura (`v2+`)
* Revisar a **Seção 7 (`MEL-xx` / `LAP-xx`)** após a aprovação e utilizar o **chat fixo `/init-projeto` (Torre de Controle)** para planejar o novo ciclo (`v2+`) a partir de `/spec-brd` (ou `/spec-prd` / `/plano-implantacao`, conforme o porte).

---

## 9. Histórico de Evolução / Re-auditoria *(preencher em Re-auditorias)*

*(Se esta for a primeira auditoria do escopo, registrar: "Primeira auditoria — linha de base estabelecida.")*

| ID Anterior | Descrição Resumida | Status Atual | Evidência da Revalidação |
| :--- | :--- | :--- | :--- |
| `<ex.: BUG-01>` | `<Resumo>` | Corrigido e Validado / Ainda Aberto / Reaberto / Aceito com Ressalva | `<ex.: Teste qa_... agora Green + regressão 100%>` |
