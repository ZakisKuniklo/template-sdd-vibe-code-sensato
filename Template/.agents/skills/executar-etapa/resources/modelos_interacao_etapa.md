# Modelos de Interação da Skill `executar-etapa`

Carregue este recurso sob demanda para padronizar a comunicação com o usuário nas Fases A, C, D e E da execução de uma etapa.

---

## Modelo 1 — Micro-Plano de Execução (Fase A — Antes de Codificar)

```markdown
### Micro-Plano — `ETP-XX`: [Nome da Etapa]

* **Objetivo (Mínimo Funcional):** [1–2 frases do que funcionará de ponta a ponta]
* **Escopo / IDs Cobertos:** `RF-xx`, `RN-xx`, `TEL-xx`, `CA-xx.x`, `COMP-xx`, `ENT-xx`, `INT-xx`, `DIR-xx`, `SEC-xx`
* **Fora de Escopo (preservado para `LAP-xx` / etapas futuras):** [itens que não serão tocados agora]

**1. Arquivos a Criar / Alterar:**
* `[criar]` `caminho/arquivo1` — [propósito curto]
* `[alterar]` `caminho/arquivo2` — [propósito curto]
* **Variáveis / Dependências previstas no `Docs/TRD.md`:** [listar ou "Nenhuma nova"]

**2. Estratégia de Testes da Etapa:**
* **Abordagem:** [Modo A — Documental Acionável | Modo B — TDD Prévio (*Red → Green*)]
* **Testes Preliminares (`TP-XX.x`):** [listar IDs e cenários resumidos]
* **Verificações Obrigatórias:** suite de regressão (`ETP-00`..anterior) + build + lint/typecheck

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

* **Objetivo:** Corrigir os achados pontuais indicados no Grupo 3 da Seção 8 do relatório de auditoria e levar todos os testes `Red` correspondentes para `Green` sem regressões.
* **IDs da Auditoria Endereçados:** `BUG-xx`, `VUL-xx`, `UX-xx`, `TST-xx`
* **Fora de Escopo (não alterar aqui):** itens `MEL-xx` futuros ou achados `DOC-xx` que exijam atualização prévia nas especificações.

**1. Arquivos de Produção / Configuração a Alterar:**
* `[alterar]` `caminho/arquivo1` — [correção objetiva vinculada ao ID]
* `[alterar]` `caminho/arquivo2` — [correção objetiva vinculada ao ID]

**2. Validação e Testes (`Red → Green`):**
* **Testes `Red` do QA que devem passar a `Green`:** [listar caminhos e nomes dos testes `Red` da Seção 3.2 do relatório]
* **Verificações Obrigatórias:** suíte completa de regressão (dev + QA) + build + lint/typecheck
* **Registro Pós-Correção:** Seção 13 (`CHANGELOG` tipo `Ajuste` e `ERR-xx`) + `Docs/STATUS.md` apontando para `/auditoria-qa` *(Modo Re-auditoria)*

**3. Dúvidas antes de começar (se houver — máx. 4):**
1. [Pergunta objetiva + recomendação técnica]

Posso iniciar estas correções conforme o Micro-Plano acima?
```

---

## Modelo 2 — Relatório de Entrega e Roteiro Manual (Fase C — `Aguardando Validação`)

```markdown
### Entrega para Validação — `ETP-XX`: [Nome da Etapa] (Iteração #N)

* **Status Atualizado:** `Aguardando Validação` (atualizado em `Docs/PLANO_IMPLANTACAO.md` e `Docs/STATUS.md`)
* **O que foi entregue:** [resumo objetivo do mínimo funcional e IDs atendidos]

**1. Arquivos Criados / Alterados:**
* `caminho/arquivo1` — [resumo]
* `caminho/arquivo2` — [resumo]

**2. Evidências de Testes e Qualidade:**
* **Testes Preliminares (`TP-XX.x`):** Passando (`N/N`) — `[comando executado e resumo real da saída]`
* **Regressão (etapas anteriores):** Passando (`M/M`) — `[resumo real]`
* **Build / Lint / Typecheck:** Passando — `[comandos executados]`

**3. Erros / Incidentes Registrados (`ERR-xx`) e Notas para Fase 3.3:**
* [Listar `ERR-xx` registrados na Seção 13.2 ou "Nenhum erro relevante nesta iteração"]
* [Notas de segurança/UX não bloqueantes para Fase 3.3, se houver]

**4. Roteiro de Validação Manual:**
* **Preparação / Comandos:**
  ```text
  [comandos exatos para rodar/subir localmente]
  ```
* **Passo a passo:**
  1. [Ação no caminho feliz → resultado esperado]
  2. [Ação no cenário de erro/validação → mensagem/estado esperado]
  3. [Verificação de persistência ou efeito colateral]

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

## Modelo 4 — Proposta Transparente de Commit Git (Fase E — Após Aprovação da Etapa)

```markdown
### Proposta de Commit Git — `ETP-XX` Aprovada

Antes de executar qualquer comando Git, revise todos os detalhes abaixo:

* **Branch atual:** `[nome-da-branch]`
* **Estratégia / Merge previsto:** [Commit direto na branch atual | Merge de `feat/etp-xx-...` para `main` após o commit]
* **Verificação de segurança:** confirmado que nenhum arquivo `.env`, credencial ou artefato temporário está incluído.

**Arquivos incluídos no commit:**
* `[A]` `caminho/arquivo-novo`
* `[M]` `caminho/arquivo-alterado`
* `[M]` `Docs/PLANO_IMPLANTACAO.md`
* `[M]` `Docs/STATUS.md`

**Mensagem de commit proposta:**
```text
feat(ETP-XX): [resumo curto e imperativo do mínimo funcional entregue]

- Implementa [IDs: RF-xx, RN-xx, TEL-xx, COMP-xx] conforme Docs/TRD.md
- Valida testes preliminares TP-XX.1..TP-XX.N e suite completa de regressão
- Atualiza Docs/PLANO_IMPLANTACAO.md (Seções 2, 3 e 13) e Docs/STATUS.md
```

**Comandos Git exatos a executar:**
```text
git add <arquivos listados>
git commit -m "..."
```
*(Observação: nenhum `git push` ou comando destrutivo será executado sem sua autorização explícita.)*

Você deseja que eu execute este commit local agora, ajustar a mensagem/arquivos ou prefere commitar manualmente?
```
