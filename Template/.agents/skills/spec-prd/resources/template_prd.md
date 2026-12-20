# PRD — Product Requirements Document: [Nome do Projeto]

* **Versão:** 1.0
* **Data:** YYYY-MM-DD
* **Perfil do Projeto:** Enxuto | Completo
* **Referência:** [BRD.md](./BRD.md) (v1.0)
* **Outros Documentos Analisados:** [listar arquivos adicionais lidos, ou "Nenhum"]
* **Status:** Em Revisão | Aprovado

---

## 1. Visão do Produto e Recorte do MVP
<!-- [Obrigatória] Descreva claramente o que o aplicativo/produto será, como entrega os objetivos do BRD (OBJ-xx) e qual é o recorte exato do MVP (versão 1). -->

## 2. Perfis e Matriz de Permissões
<!-- [Obrigatória — tabela simplificada no Enxuto, completa no Completo] -->
| Funcionalidade / Área | PER-01 (...) | PER-02 (...) |
| :--- | :--- | :--- |
| ... | Criar / Ver / Editar | Apenas Ver |

## 3. Jornadas e Fluxos de Usuário
<!-- [Obrigatória] -->
### FLX-01: [Nome do Fluxo Principal]
* **Perfil:** PER-01
* **Objetivo:** ... (`OBJ-xx`)
* **Pré-condição:** ...
* **Passo a passo:**
  1. ...
  2. ...
* **Fluxos Alternativos / Exceções:** ...
* **Resultado Esperado:** ...

## 4. Mapa de Telas / Interfaces e Experiência (UX)
<!-- [Obrigatória — estruturada em ambos os perfis (Enxuto e Completo)] Para produtos CLI, Bot ou API, substituir "Tela" pelo comando, ponto de interação ou fluxo conversacional mantendo os IDs TEL-xx. -->
* **Canal / Formato Principal:** Web Desktop | Web Responsivo | Mobile | CLI | Bot | API
* **Diretrizes de Experiência e Linguagem:** referências visuais, tom de voz, simplicidade e pontos críticos de usabilidade.

### 4.1. Fluxo de Navegação
<!-- [Obrigatória] Diagrama Mermaid simples (flowchart LR ou flowchart TD) ligando as telas/interfaces (TEL-xx). -->
```mermaid
flowchart LR
    TEL01["TEL-01: Tela Inicial"] --> TEL02["TEL-02: Fluxo Principal"]
    TEL02 --> TEL03["TEL-03: Confirmação / Resultado"]
```

### 4.2. Catálogo de Telas / Interfaces
<!-- [Obrigatória] -->
| ID | Tela / Interface | Perfis (`PER-xx`) | Objetivo | Informações e Ações Principais | Navega Para | Estados Essenciais (Vazio / Erro / Carregamento / Sem Permissão) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TEL-01 | ... | PER-01 | ... | ... | TEL-02 | ... |

## 5. Requisitos Funcionais e Critérios de Aceite
<!-- [Obrigatória] -->
### 5.1. Lista Consolidada de Requisitos Funcionais
| ID | Funcionalidade | Descrição Objetiva | Prioridade | Telas / Fluxos | Origem (BRD) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF-01 | ... | ... | MVP (Essencial) | TEL-01, FLX-01 | OBJ-01, RN-01 |
| RF-02 | ... | ... | Pós-MVP | TEL-02 | OBJ-02 |

### 5.2. Detalhamento e Critérios de Aceite (MVP)
<!-- [Obrigatória] Todo RF-xx marcado como "MVP (Essencial)" deve conter ao menos 1 cenário de sucesso e 1 de erro/exceção no formato Dado / Quando / Então, servindo de base para os testes do TRD na Fase 3. -->
#### RF-01 — [Nome da Funcionalidade]
* **Descrição:** ...
* **Telas / Fluxos:** TEL-01, FLX-01
* **Regras de Negócio Aplicadas:** RN-01
* **Critérios de Aceite:**
  * **CA-01.1 (Sucesso):** Dado [contexto], quando [ação], então [resultado esperado].
  * **CA-01.2 (Erro / Exceção):** Dado [entrada inválida ou condição de falha], quando [ação], então [mensagem ou comportamento esperado].

## 6. Requisitos Não Funcionais de Produto
<!-- [Obrigatória] Focar exclusivamente no que é observável na experiência do produto (Usabilidade | Acessibilidade | Desempenho Percebido | Offline | Notificações | Idioma); alimentam os RT-xx do TRD. -->
| ID | Categoria | Requisito Observável | Origem (BRD/RF) |
| :--- | :--- | :--- | :--- |
| RNF-01 | ... | ... | RF-01 / RES-01 |

## 7. Fora do Escopo do MVP e Roadmap Futuro
<!-- [Obrigatória — lista simples no Enxuto, detalhada no Completo] -->
* **Fase 2 (Pós-MVP):** ...
* **Fora de Escopo (Não Previsto):** ...

## 8. Critérios de Pronto do MVP (Definition of Done de Produto)
<!-- [Completo — omitir no Enxuto se não aplicável] -->
* ...

## 9. Rastreabilidade BRD → PRD
<!-- [Completo — omitir no Enxuto] -->
| Origem no BRD (`OBJ` / `RN` / `RES`) | Fluxos (`FLX-xx`) | Telas (`TEL-xx`) | Requisitos (`RF-xx` / `RNF-xx`) | Cobertura no MVP |
| :--- | :--- | :--- | :--- | :--- |
| OBJ-01 / RN-01 | FLX-01 | TEL-01 | RF-01, RNF-01 | Total |

## 10. Pendências de Produto em Aberto
<!-- [Obrigatória se houver itens — omitir se vazia] Itens marcados como Bloqueante impedem a aprovação final do PRD. -->
| ID | Pendência `[A validar]` | Criticidade (Bloqueante / Não Bloqueante) | Responsável | Impacto no Produto |
| :--- | :--- | :--- | :--- | :--- |
| PEN-01 | ... | Bloqueante | ... | ... |

## 11. Aprovação e Encaminhamento
<!-- [Obrigatória] -->
* **Aprovado por:** [Usuário] em YYYY-MM-DD
* **Sincronização com BRD:** Sem alterações necessárias | `Docs/BRD.md` atualizado em YYYY-MM-DD
* **Próxima etapa:** Especificação Técnica (`spec-trd`)
