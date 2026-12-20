# STATUS — [Nome do Projeto]

> **Painel vivo do projeto (barramento central entre o Chat Consultor `/init-projeto` e os chats especialistas).** Mantenha este arquivo sempre atualizado ao aprovar artefatos, avançar etapas ou encerrar sessões.

---

## 1. Metadados do Projeto

* **Nome do Projeto:** `[A preencher no /init-projeto]`
* **Ideia Central:** `[1 a 2 frases — a preencher no /init-projeto]`
* **Perfil SDD:** `[Enxuto | Completo]`
* **Data de Criação:** `YYYY-MM-DD`
* **Última Atualização:** `YYYY-MM-DD HH:MM`
* **Versionamento Git:** `[Não configurado | Configurado — estratégia a definir no Plano]`
* **Fase / Etapa Atual:** `Fase 1 — Aguardando Inicialização (/init-projeto)`

---

## 2. Mapa de Progresso das Fases

* [ ] **Fase 1:** Setup e Inicialização (`/init-projeto` — Chat Fixo Consultor)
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
| `README.md` | `/init-projeto` (Consultor) | Pendente | — | Personalizar na Fase 1 |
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

*(Qualificar pendências de especificação com o documento de origem: `BRD/PEN-01`, `PRD/PEN-01`, `TRD/PEN-01`, `PLANO/PEN-01`; achados de auditoria com `DOC-xx`, `BUG-xx`, `VUL-xx`, `UX-xx`, `TST-xx`.)*

* [ ] Executar `/init-projeto` para inicializar o projeto e validar o ambiente.

---

## 7. Última Sessão e Próximo Passo Imediato

* **Última Sessão Salva:** `Nenhuma sessão registrada ainda`
* **Próxima Ação Recomendada:** Executar `/init-projeto` neste chat inicial (que deverá ser mantido separado como seu **Chat Consultor / Torre de Controle** durante todo o projeto).
* **Próximo Comando Pronto:** `/init-projeto`
