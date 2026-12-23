# BRD — Business Requirements Document: [Nome do Projeto]

* **Versão:** 1.0
* **Data:** YYYY-MM-DD
* **Perfil do Projeto:** Enxuto | Completo
* **Origem:** Novo Projeto | Projeto Convertido (Docs/CONTEXTO_CONVERSAO.md)
* **Status:** Em Revisão | Aprovado

---

## 1. Resumo Executivo
<!-- [Obrigatória] 1 a 2 parágrafos resumindo contexto, problema e valor esperado. -->

## 2. Problema e Oportunidade
<!-- [Obrigatória] -->
* **Situação Atual:** como o processo funciona hoje e quais são as principais dores.
* **Impacto do Problema:** custos, atrasos, retrabalho, erros ou oportunidades perdidas.

## 3. Objetivos de Negócio e Critérios de Sucesso
<!-- [Obrigatória] -->
| ID | Objetivo | Indicador de Sucesso (KPI) | Meta / Referência |
| :--- | :--- | :--- | :--- |
| OBJ-01 | ... | ... | ... |

## 4. Perfis de Usuários e Stakeholders
<!-- [Obrigatória] -->
| ID | Perfil / Papel | Tipo (Usuário / Stakeholder) | Principal Necessidade | Poder / Alçada |
| :--- | :--- | :--- | :--- | :--- |
| PER-01 | ... | ... | ... | ... |

## 5. Glossário de Domínio
<!-- [Obrigatória no Completo — opcional no Enxuto quando o domínio for trivial] -->
| Termo / Conceito | Definição de Negócio | Sinônimos / Observação |
| :--- | :--- | :--- |
| ... | ... | ... |

## 6. Fluxo Macro do Processo (As-Is → To-Be)
<!-- [Completo — omitir no Enxuto] -->
* **Gatilho de Início e Condição de Conclusão:** ...
* **Processo Atual (As-Is) e Gargalos:** ...
* **Processo Desejado (To-Be):** ...

## 7. Regras de Negócio
<!-- [Obrigatória] Categorias sugeridas: Cálculo | Validação | Permissão-Alçada | Estado | Política-Exceção -->
| ID | Categoria | Regra de Negócio | Exceções / Casos de Borda | Impacto / Observação |
| :--- | :--- | :--- | :--- | :--- |
| RN-01 | ... | ... | ... | ... |

## 8. Escopo de Negócio
<!-- [Obrigatória] -->
### 8.1. Dentro do Escopo (Núcleo / MVP)
<!-- Em projetos convertidos, separar claramente o que já existe e permanece (Baseline) do que é Novo / Ajuste. -->
* ...

### 8.2. Fora do Escopo (Explícito)
* ...

### 8.3. Fases Futuras (Pós-MVP)
<!-- [Completo — opcional no Enxuto] -->
* ...

### 8.4. Fluxo Principal e Entradas/Saídas
<!-- [Condicional — preencher APENAS no Perfil Enxuto quando houver dispensa do PRD; omitir nos demais casos] -->
* **Fluxo Principal:** ...
* **Entradas Esperadas:** ...
* **Saídas / Resultados Esperados:** ...

## 9. Restrições de Negócio, Ecossistema e Conformidade
<!-- [Obrigatória] -->
| ID | Tipo (Legal / Prazo / Orçamento / Operacional / Ecossistema) | Descrição |
| :--- | :--- | :--- |
| RES-01 | ... | ... |

## 10. Dados, Entradas/Saídas e Migração de Legado
<!-- [Completo — omitir no Enxuto] -->
* **Entradas de Negócio e Origem:** ...
* **Saídas Obrigatórias (Relatórios, Comprovantes, Notificações):** ...
* **Migração de Dados Legados:** ...

## 11. Operação, Premissas, Dependências e Riscos
<!-- [Completo — omitir no Enxuto] -->
* **Sazonalidade, Picos e Janelas Críticas:** ...
* **Auditoria, Rastreabilidade e Retenção de Dados:** ...
* **Estratégia de Virada (Rollout):** ...
* **Premissas:** ...
* **Dependências Externas:** ...
* **Riscos de Negócio e Mitigação:** ...

## 12. Dúvidas em Aberto e Decisões Pendentes
<!-- [Obrigatória se houver itens] Itens marcados como Bloqueante impedem a aprovação final do BRD. -->
| ID | Pendência `[A validar]` | Criticidade (Bloqueante / Não Bloqueante) | Responsável | Impacto |
| :--- | :--- | :--- | :--- | :--- |
| PEN-01 | ... | Bloqueante | ... | ... |

## 13. Aprovação e Encaminhamento
<!-- [Obrigatória] -->
* **Aprovado por:** [Usuário] em YYYY-MM-DD
* **Fechamento de Conversão (se aplicável):** Todas as lacunas `CONV-xx` de `/spec-brd` resolvidas | Não aplicável (Novo Projeto)
* **Próxima etapa definida:** PRD Completo | PRD Enxuto | Avançar direto para TRD (justificativa obrigatória)
