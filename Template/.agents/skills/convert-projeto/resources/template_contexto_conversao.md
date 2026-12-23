# Contexto Consolidado de Conversão SDD — [Nome do Projeto]

> **Dossiê de descoberta gerado por `/convert-projeto` (modo não-destrutivo).** Este documento alimenta as skills especialistas (`/spec-brd`, `/spec-prd`, `/spec-trd`, `/plano-implantacao` e `/auditoria-qa`) com tudo o que foi extraído do código e da documentação pré-existente. Itens marcados com `[A validar]` são inferências que devem ser confirmadas com o usuário na respectiva etapa.

* **Data da Varredura:** YYYY-MM-DD HH:MM
* **Origem:** Projeto Existente (*Brownfield*)
* **Estágio Atual:** Em andamento (MVP incompleto) | Em produção / Pronto (Baseline + evolução `v2+`)
* **Perfil SDD Escolhido:** Enxuto | Completo
* **Módulos / Pastas Ignorados (por decisão do usuário):** `[Listar ou "Nenhum"]`

---

## 1. Resumo Executivo da Descoberta
* **O que o projeto faz hoje (visão consolidada):** `[Resumo claro em 1–2 parágrafos]`
* **Objetivo da conversão para SDD:** `[Ex.: organizar documentação e concluir MVP | auditar baseline em produção e planejar v2+]`
* **Estado do repositório e isolamento Git:** `[Localização exata do .git/: Raiz do workspace | Subpasta ./<nome-do-repositorio>/ | Ausente; branch principal; presença de testes; observação para o /spec-trd sobre isolamento de Docs/ e .agents/]`

---

## 2. Inventário da Documentação Pré-Existente (Preservada Intacta)
*(Salvaguarda de Confiabilidade: documentos classificados como `Desatualizada` **não** são assumidos automaticamente pelas etapas seguintes; se o usuário solicitar explicitamente usá-los, a skill especialista deve alertar sobre o risco de desatualização sem bloqueá-lo.)*

| Arquivo / Pasta | Tipo | Confiabilidade (Confiável / Parcial / Desatualizada) | Principais Informações Extraídas |
| :--- | :--- | :--- | :--- |
| `README.md` | Visão geral | Confiável | `[Resumo]` |
| `<caminho/doc_antigo.md>` | `<Spec / ADR / API / Notas>` | `<Status alinhado com usuário>` | `[Resumo]` |

---

## 3. Insumos para o BRD (`/spec-brd` — Negócio e Domínio)
* **Problema / Propósito identificado:** `[Fato dos docs/código ou inferência [A validar]]`
* **Perfis de usuário / papéis encontrados no sistema:**
  * `[Ex.: Admin, Operador, Cliente — evidência em caminho/arquivo]`
* **Entidades e termos de domínio observados:** `[Glossário preliminar]`
* **Regras de negócio extraídas do código / docs antigos:**
  * `[RN inferida 1 — evidência: arquivo:função — [A validar exceções]]`
  * `[RN inferida 2 — evidência: arquivo:função]`
* **Restrições e integrações de negócio detectadas:** `[LGPD, sistemas externos, prazos, limitações]`

---

## 4. Insumos para o PRD (`/spec-prd` — Produto, Fluxos e Telas)
* **Canal / Formato Principal:** Web Desktop | Web Responsivo | Mobile | CLI | Bot | API
* **Telas / Rotas / Comandos existentes:**

| Interface / Rota / Comando | Caminho no Código | Perfis / Acesso | Funcionalidade Observada | Estado (Pronto / Parcial / Esqueleto) |
| :--- | :--- | :--- | :--- | :--- |
| `[Ex.: /login ou Tela Login]` | `src/...` | Público | Autenticação de usuário | Pronto |

* **Fluxos principais já implementados:** `[Lista objetiva]`
* **Funcionalidades aparentes ainda incompletas ou faltantes:** `[Lista para validar no recorte do MVP]`

---

## 5. Insumos para o TRD (`/spec-trd` — Arquitetura, Stack e Contratos)
* **Stack Real Identificada:**

| Camada | Tecnologia / Versão Encontrada | Evidência (Manifesto / Arquivo) |
| :--- | :--- | :--- |
| Linguagem / Runtime | `[ex.: TypeScript / Node 20]` | `package.json` |
| Framework / UI | `[ex.: Next.js / FastAPI]` | `...` |
| Banco de Dados / ORM | `[ex.: PostgreSQL / Prisma]` | `...` |
| Testes / Qualidade | `[ex.: Vitest / Pytest / ESLint]` | `...` |
| Infra / Deploy | `[ex.: Docker / Vercel / CI]` | `...` |

* **Estilo Arquitetural, Layout Real e Localização do `.git/`:**
*(Registrar se o código e o `.git/` estão na raiz do workspace ou já isolados em `./<nome-do-repositorio>/`, para decisão de isolamento no `/spec-trd` sem mover arquivos na Fase 1.)*
```text
projeto/
├── ...
```
* **Modelo de Dados / Schemas / Entidades existentes:** `[Lista resumida das tabelas/modelos encontrados]`
* **Endpoints internos e Integrações externas encontradas:** `[APIs, webhooks, SDKs externos]`
* **Variáveis de Ambiente Referenciadas (SOMENTE nomes — NUNCA valores reais):**
  * `EXEMPLO_VAR`: finalidade aparente (encontrada em `.env.example` / código)
* **Comandos Reais de Execução, Build, Lint e Testes:**
  * Execução local: `...`
  * Build: `...`
  * Lint / Typecheck: `...`
  * Testes: `...`

---

## 6. Estado Atual de Implementação e Testes (Insumos para `/plano-implantacao` e `/auditoria-qa`)
* **Módulos já implementados (*Baseline*):** `[Lista de entregas que já funcionam hoje]`
* **Suíte de testes atual:** `[Ex.: N arquivos em tests/, tipo unitário/integração, runner configurado ou ausente]`
* **Sinais de trabalho em aberto (`TODO` / `FIXME` / módulos parciais):** `[Resumo objetivo]`

---

## 7. Riscos, Dívidas Técnicas e Alertas de Segurança (Observados na Varredura)
*(Apenas diagnóstico informativo — nunca incluir valores reais de credenciais/tokens.)*
* `[Ex.: Possível segredo hardcoded ou .env versionado — verificar arquivo X na Fase 3.3]`
* `[Ex.: Ausência de testes automatizados na regra de cálculo em arquivo Y]`
* `[Ex.: Documentação antiga Z diverge da implementação atual em W]`

---

## 8. Lacunas e Pontos `[A validar]` nas Etapas Especialistas

| ID | Etapa Alvo (`/spec-brd`, `/spec-prd`, `/spec-trd`, `/plano-implantacao`, `/auditoria-qa`) | Ponto `[A validar]` | Motivo / Evidência |
| :--- | :--- | :--- | :--- |
| CONV-01 | `/spec-brd` | `[Ex.: Confirmar exceções da regra de cancelamento]` | Encontrado no código, sem regra de estorno clara |
| CONV-02 | `/spec-prd` | `[Ex.: Confirmar se módulo X entra no MVP ou Pós-MVP]` | Tela existe parcialmente em `src/...` |
| CONV-03 | `/spec-trd` | `[Ex.: Definir isolamento do Git (.git/ na raiz -> mover para ./<nome-do-repositorio>/ ou ignorar artefatos SDD)]` | `.git/` encontrado na raiz do workspace |
| CONV-04 | `/plano-implantacao` | `[Ex.: Confirmar quais módulos entram como Baseline e onde faltam testes de caracterização]` | Cobertura de testes parcial |
| CONV-05 | `/auditoria-qa` | `[Ex.: Verificar alerta de segurança/segredo ou risco listado na Seção 7]` | Sinal identificado na varredura inicial |

---

## 9. Roteiro Recomendado de Conversão SDD
* **Fluxo sugerido para este projeto:**
  1. **Chat novo → `/spec-brd`** *(consolidar e validar regras de negócio a partir da Seção 3)*
  2. **Chat novo → `/spec-prd`** *(consolidar telas/fluxos/MVP a partir da Seção 4 — ou registrar dispensa formal no BRD se Enxuto simples)*
  3. **Chat novo → `/spec-trd`** *(documentar arquitetura real, ADRs e diretrizes `DIR-xx` a partir da Seção 5)*
  4. **Próximo passo pós-TRD:** `[Projeto em andamento: /plano-implantacao (Baseline + etapas restantes) -> /executar-etapa -> /auditoria-qa | Projeto em produção: /auditoria-qa (Auditoria de Baseline) -> ciclo v2+ via /plano-implantacao]`
* **Acompanhamento contínuo:** manter um chat fixo separado com `/init-projeto` para acompanhar o progresso desta conversão e obter o comando pronto de cada etapa.
