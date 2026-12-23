# Modelos de Interação da Skill `executar-etapa`

Carregue este recurso sob demanda para padronizar a comunicação com o usuário nas Fases A, C, D e E da execução de uma etapa.

---

## Modelo 1 — Micro-Plano de Execução (Fase A — Antes de Codificar)

```markdown
### Micro-Plano — `ETP-XX`: [Nome da Etapa]

* **Pasta do Repositório / Código-Fonte:** `./<nome-do-repositorio>/` *(conforme `Docs/TRD.md` e `Docs/PLANO_IMPLANTACAO.md`)*
* **Objetivo (Mínimo Funcional):** [1–2 frases do que funcionará de ponta a ponta]
* **Escopo / IDs Cobertos:** `RF-xx`, `RN-xx`, `TEL-xx`, `CA-xx.x`, `COMP-xx`, `ENT-xx`, `INT-xx`, `DIR-xx`, `SEC-xx` *(ou `BUG-xx`/`VUL-xx`/`UX-xx`/`TST-xx` em etapa de remediação)*
* **Fora de Escopo (preservado para `LAP-xx` / etapas futuras):** [itens que não serão tocados agora]
* **Proteção *Brownfield* (se projeto convertido):** módulos `Baseline (Já Implementado)` fora desta etapa e `Módulos Ignorados` permanecerão intactos.

**1. Arquivos a Criar / Alterar em `./<nome-do-repositorio>/`:**
* `[criar]` `./<nome-do-repositorio>/caminho/arquivo1` — [propósito curto]
* `[alterar]` `./<nome-do-repositorio>/caminho/arquivo2` — [propósito curto]
* **Variáveis / Dependências previstas no `Docs/TRD.md`:** [listar ou "Nenhuma nova" — atualizar `.env.example` dentro de `./<nome-do-repositorio>/` se aplicável]

**2. Estratégia de Testes da Etapa:**
* **Abordagem:** [Modo A — Documental Acionável | Modo B — TDD Prévio (*Red → Green*) | Caracterização de `Baseline` (`ETP-00`)]
* **Testes Preliminares (`TP-XX.x`):** [listar IDs e cenários resumidos — na `ETP-00`, incluir `TP-00.3` de isolamento do Git]
* **Verificações Obrigatórias:** suite completa de regressão (`ETP-00`..anterior + testes permanentes de auditoria) + build + lint/typecheck

**3. Pontos de Atenção / Riscos (`RSK-xx` / `ERR-xx` anteriores):**
* [listar se houver, ou "Nenhum risco específico além do previsto no plano"]

**4. Dúvidas antes de começar (se houver — máx. 4):**
1. [Pergunta objetiva + recomendação técnica]

Posso iniciar a implementação da `ETP-XX` conforme este Micro-Plano?
```

---

## Modelo 1B — Micro-Plano de Correção Pós-Auditoria (`Docs/auditorias/` — Grupo 3)

*(Usar quando `/executar-etapa` for acionada para correções pontuais vindas de um relatório de auditoria QA sem necessidade de alterar o `Docs/PLANO_IMPLANTACAO.md`.)*

```markdown
### Micro-Plano de Correção Pós-Auditoria — `[YYYY-MM-DD_HHMM_auditoria_qa.md]`

* **Pasta do Repositório / Código-Fonte:** `./<nome-do-repositorio>/` *(conforme `Docs/TRD.md`)*
* **Objetivo:** Corrigir os achados pontuais indicados no Grupo 3 da Seção 8 do relatório de auditoria e levar todos os testes `Red` correspondentes para `Green` sem regressões nem enfraquecimento dos testes do QA.
* **IDs da Auditoria Endereçados:** `BUG-xx`, `VUL-xx`, `UX-xx`, `TST-xx`
* **Fora de Escopo (não alterar aqui):** itens `MEL-xx` futuros, módulos `Baseline`/`Módulos Ignorados` fora do achado, ou `DOC-xx` que exijam atualização prévia nas especificações.

**1. Arquivos de Produção / Configuração a Alterar em `./<nome-do-repositorio>/`:**
* `[alterar]` `./<nome-do-repositorio>/caminho/arquivo1` — [correção objetiva vinculada ao ID]
* `[alterar]` `./<nome-do-repositorio>/caminho/arquivo2` — [correção objetiva vinculada ao ID]

**2. Validação e Testes (`Red → Green`):**
* **Testes `Red` do QA que devem passar a `Green` (mantidos íntegros):** [listar caminhos e nomes dos testes `Red` da Seção 3.2 do relatório]
* **Verificações Obrigatórias:** suíte completa de regressão (dev + QA) + build + lint/typecheck em `./<nome-do-repositorio>/`
* **Registro Pós-Correção:** Seção 13 (`CHANGELOG` tipo `Ajuste` e `ERR-xx`) + `Docs/STATUS.md` apontando para chat novo com `/auditoria-qa` *(Modo Re-auditoria)*

**3. Dúvidas antes de começar (se houver — máx. 4):**
1. [Pergunta objetiva + recomendação técnica]

Posso iniciar estas correções conforme o Micro-Plano acima?
```

---

## Modelo 2 — Relatório de Entrega e Roteiro Manual (Fase C — `Aguardando Validação`)

```markdown
### Entrega para Validação — `ETP-XX`: [Nome da Etapa] (Iteração #N)

* **Pasta do Repositório / Código-Fonte:** `./<nome-do-repositorio>/`
* **Status Atualizado:** `Aguardando Validação` (atualizado em `Docs/PLANO_IMPLANTACAO.md` e `Docs/STATUS.md`, fora do Git da aplicação)
* **O que foi entregue:** [resumo objetivo do mínimo funcional e IDs atendidos]

**1. Arquivos Criados / Alterados em `./<nome-do-repositorio>/`:**
* `./<nome-do-repositorio>/caminho/arquivo1` — [resumo]
* `./<nome-do-repositorio>/caminho/arquivo2` — [resumo]

**2. Evidências de Testes e Qualidade:**
* **Testes Preliminares (`TP-XX.x` / QA `Red → Green`):** Passando (`N/N`) — `[comando executado em ./<nome-do-repositorio>/ e resumo real da saída]`
* **Regressão (etapas anteriores + auditoria):** Passando (`M/M`) — `[resumo real]`
* **Build / Lint / Typecheck:** Passando — `[comandos executados]`
* **Isolamento Git / Higiene:** confirmado zero segredos hardcoded e zero artefatos SDD (`Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`) rastreados *(na `ETP-00`, evidenciar `TP-00.3`)*.

**3. Erros / Incidentes Registrados (`ERR-xx`) e Notas para Fase 3.3:**
* [Listar `ERR-xx` registrados na Seção 13.2 ou "Nenhum erro relevante nesta iteração"]
* [Notas de segurança/UX não bloqueantes para Fase 3.3, se houver]

**4. Roteiro de Validação Manual:**
* **Preparação / Comandos (a partir de `./<nome-do-repositorio>/`):**
  ```text
  cd ./<nome-do-repositorio>
  [comandos exatos para rodar/subir localmente]
  ```
* **Passo a passo:**
  1. [Ação no caminho feliz → resultado esperado]
  2. [Ação no cenário de erro/validação → mensagem/estado esperado]
  3. [Verificação de persistência, efeito colateral ou isolamento Git na `ETP-00`]

*(Se quiser que eu suba o ambiente local para você testar, basta me avisar.)*

Pode testar seguindo o roteiro acima e me confirmar se **aprova a `ETP-XX`** ou se encontrou algum bug ou ponto de ajuste?
```

---

## Modelo 3 — Tabela de Triagem de Feedback (Fase D — Quando houver retornos mistos)

```markdown
### Triagem do Feedback — `ETP-XX`

| # | Apontamento | Classificação Proposta | Ação |
| :--- | :--- | :--- | :--- |
| 1 | [Descrição] | **Bug (Mínimo Funcional)** | Entra em `Em Ajuste` agora (+ `ERR-xx` na Seção 13.2) e re-testamos |
| 2 | [Descrição] | **Lapidação Pequena (`LAP-xx`)** | Anotar na Seção 8 (Iteração de Lapidação / Fase 3.3) sem bloquear a etapa |
| 3 | [Descrição] | **Melhoria Grande (`MEL-xx`)** | Registrar nas Seções 8 e 10 — **passará pelo QA primeiramente** (fora do MVP atual) |
| 4 | [Descrição] | **Impacto em `BRD`/`PRD`/`TRD`** | Pausar e sincronizar formalmente os documentos antes de alterar código |

Confirma esta classificação para eu prosseguir?
```

---

## Modelo 4 — Proposta Transparente de Commit Git Isolado (Fase E — Após Aprovação)

```markdown
### Proposta de Commit Git Isolado — `ETP-XX` Aprovada *(ou Correção Pós-Auditoria)*

Antes de executar qualquer comando Git, revise todos os detalhes abaixo:

* **Repositório Git Alvo:** `./<nome-do-repositorio>/` *(ou raiz legado com artefatos SDD ignorados conforme `Docs/TRD.md`)*
* **Branch atual:** `[nome-da-branch]`
* **Estratégia / Merge previsto:** [Commit direto na branch atual | Merge de `feat/etp-xx-...` para `main` após o commit]
* **Verificação de isolamento e segurança:** confirmado que nenhum arquivo `.env`, credencial, artefato temporário **nem arquivos de governança SDD (`Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`)** estão incluídos no commit.
* **Documentação SDD (fora do Git da aplicação):** `Docs/PLANO_IMPLANTACAO.md` (Seções 2, 3 e 13) e `Docs/STATUS.md` já foram atualizados localmente no workspace SDD.

**Arquivos de código e testes incluídos no commit (relativos a `./<nome-do-repositorio>/`):**
* `[A]` `caminho/arquivo-novo`
* `[M]` `caminho/arquivo-alterado`
* `[A]` `tests/caminho/teste_etp_xx`

**Mensagem de commit proposta:**
```text
feat(ETP-XX): [resumo curto e imperativo do mínimo funcional entregue]

- Implementa [IDs: RF-xx, RN-xx, TEL-xx, COMP-xx] conforme especificação técnica
- Valida testes preliminares TP-XX.1..TP-XX.N e suite completa de regressão
- [Opcional: referencia correção de ERR-xx ou achados BUG-xx/VUL-xx/UX-xx/TST-xx]
```

**Comandos Git exatos a executar:**
```text
git -C ./<nome-do-repositorio> add <arquivos listados>
git -C ./<nome-do-repositorio> commit -m "..."
```
*(Observação: nenhum `git push` ou comando destrutivo será executado sem sua autorização explícita.)*

Você deseja que eu execute este commit local agora, ajustar a mensagem/arquivos ou prefere commitar manualmente?
```
