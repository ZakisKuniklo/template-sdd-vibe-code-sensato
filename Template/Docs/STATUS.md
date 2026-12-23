# STATUS — [Nome do Projeto]

> **Painel vivo do projeto (barramento central entre o Chat Consultor `/init-projeto` e os chats especialistas).** Mantenha este arquivo sempre atualizado ao aprovar artefatos, avançar etapas ou encerrar sessões.

---

## 1. Metadados do Projeto

* **Nome do Projeto:** `[A preencher no /init-projeto ou /convert-projeto]`
* **Origem do Projeto:** `[Novo (/init-projeto) | Existente — Em andamento (/convert-projeto) | Existente — Em produção (/convert-projeto)]`
* **Ideia Central:** `[1 a 2 frases — a preencher na Fase 1]`
* **Perfil SDD:** `[Enxuto | Completo]`
* **Data de Criação:** `YYYY-MM-DD`
* **Última Atualização:** `YYYY-MM-DD HH:MM`
* **Repositório / Pasta do Código:** `[./<nome-do-repositorio>/ — a confirmar no /spec-trd | Legado na raiz — a alinhar no /spec-trd]`
* **Versionamento Git:** `[Isolado em ./<nome-do-repositorio>/ — a inicializar na ETP-00 | Legado na raiz — a alinhar no /spec-trd]`
* **Fase / Etapa Atual:** `Fase 1 — Aguardando Inicialização (/init-projeto ou /convert-projeto)`

---

## 2. Mapa de Progresso das Fases

* [ ] **Fase 1:** Setup (`/init-projeto` — Chat Fixo Consultor) ou Conversão (`/convert-projeto` para projetos existentes)
* [ ] **Fase 2.1:** Levantamento de Negócio — BRD (`/spec-brd`)
* [ ] **Fase 2.2:** Especificação de Produto — PRD (`/spec-prd` ou dispensa formal no Enxuto)
* [ ] **Fase 2.3:** Especificação Técnica — TRD (`/spec-trd`)
* [ ] **Fase 3.1:** Plano de Implantação (`/plano-implantacao`)
* [ ] **Fase 3.2:** Desenvolvimento Iterativo do MVP (`/executar-etapa` — `ETP-00`..`ETP-NN`)
* [ ] **Fase 3.3:** Auditoria de QA, Testes, Segurança e UX (`/auditoria-qa`)
* [ ] **Ciclo `v2+` (Opcional):** Evolução pós-MVP a partir dos `MEL-xx` aprovados

---

## 3. Status dos Artefatos SDD

| Artefato | Skill / Papel | Status | Versão / Data | Observação |
| :--- | :--- | :--- | :--- | :--- |
| `README.md` | `/init-projeto` (Consultor) | Pendente | — | Personalizar na Fase 1 *(ou preservar intacto se convertido)* |
| `Docs/CONTEXTO_CONVERSAO.md` | `/convert-projeto` (Descoberta) | N/A *(somente projetos existentes)* | — | Dossiê de engenharia reversa não-destrutiva |
| `Docs/BRD.md` | `/spec-brd` (Analista de Negócios) | Pendente | — | Pré-requisito para PRD e TRD |
| `Docs/PRD.md` | `/spec-prd` (Product Owner) | Pendente | — | Obrigatório (ou `Dispensado` no Enxuto conforme BRD §§8.4 e 13) |
| `Docs/TRD.md` | `/spec-trd` (Arquiteto / Analista) | Pendente | — | Pré-requisito para Plano e Código |
| `Docs/PLANO_IMPLANTACAO.md` | `/plano-implantacao` (Tech Lead) | Pendente | — | Documento vivo de etapas, `LAP`/`MEL` e `CHANGELOG` |
| `Docs/auditorias/` | `/auditoria-qa` (Auditor QA/Sec/UX) | Pendente | — | Relatórios e veredito formal |

---

## 4. Estado de Execução e Qualidade (Fase 3)

* **Abordagem de Testes Preliminares:** `[A definir no /plano-implantacao: Modo A | Modo B]`
* **Etapa Atual (`ETP-xx`):** `Nenhuma iniciada`
* **Última Auditoria QA:** `Nenhuma executada`
* **Veredito Formal QA:** `N/A`
* **Testes `Red` Abertos (Bugs Reais do QA):** `0`
* **Fila de Melhorias Futuras (`MEL-xx`):** `0`

---

## 5. Decisões-Chave Consolidadas

* *(Nenhuma decisão registrada ainda — iniciar com `/init-projeto`.)*

---

## 6. Pendências e Bloqueios Abertos

*(Qualificar pendências com o documento/origem para evitar colisões: `BRD/PEN-01`, `PRD/PEN-01`, `TRD/PEN-01`, `PLANO/PEN-01`, `CONV-01`, `QA/BUG-01`, `QA/VUL-01`, `QA/UX-01`, `QA/DOC-01`.)*

* [ ] Executar `/init-projeto` (projeto novo) ou `/convert-projeto` (projeto já existente) para iniciar o projeto e validar o ambiente.

---

## 7. Última Sessão e Próximo Passo Imediato

* **Última Sessão Salva:** `Nenhuma sessão registrada ainda`
* **Próxima Ação Recomendada:** Executar `/init-projeto` (projeto novo — mantendo este chat separado como **Torre de Controle**) ou `/convert-projeto` (se estiver convertendo um projeto já existente).
* **Próximo Comando Pronto:** `/init-projeto` *(ou `/convert-projeto` para projeto existente)*
