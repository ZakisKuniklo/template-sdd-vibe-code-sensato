# TRD — Technical Requirements Document: [Nome do Projeto]

* **Versão:** 1.0
* **Data:** YYYY-MM-DD
* **Origem:** Novo Projeto | Projeto Convertido (`Docs/CONTEXTO_CONVERSAO.md`)
* **Perfil do Projeto:** Enxuto | Completo
* **Pasta do Código-Fonte (Repositório Git):** `./<nome-do-repositorio>/` *(repositório Git isolado — ignora `Docs/` e `.agents/`)*
* **Referências:** [BRD.md](./BRD.md) (v1.0) | [PRD.md](./PRD.md) (v1.0 ou Dispensado conforme Seções 8.4 e 13 do BRD)
* **Outros Documentos Analisados:** [listar arquivos adicionais lidos, ou "Nenhum"]
* **Status:** Em Revisão | Aprovado

---

## 1. Visão Geral da Arquitetura
<!-- [Obrigatória] Descreva o estilo arquitetural escolhido (ex.: monólito modular, full-stack web, SPA + API REST, CLI modular), o racional da escolha e inclua um diagrama Mermaid simples (flowchart LR ou flowchart TD). -->

```mermaid
flowchart LR
    U["Usuário / Cliente"] --> A["Aplicação / Interface"]
    A --> B["Regras de Negócio / Domínio"]
    B --> C["Persistência / Integrações"]
```

## 2. Requisitos Técnicos e Não Funcionais
<!-- [Obrigatória] Traduz os RNF-xx observáveis do PRD e demais restrições técnicas em metas mensuráveis. Categorias sugeridas: Desempenho | Escala | Compatibilidade | Ambiente | Custo | Disponibilidade | Operação -->
| ID | Categoria | Requisito Técnico Mensurável | Origem (BRD/PRD) |
| :--- | :--- | :--- | :--- |
| RT-01 | ... | ... | RNF-01 / RF-01 / RES-01 |

## 3. Stack Tecnológica
<!-- [Obrigatória] -->
| Camada | Tecnologia / Versão Alvo | Papel no Projeto | Justificativa |
| :--- | :--- | :--- | :--- |
| Linguagem / Runtime | ... | ... | ... |
| Framework / UI | ... | ... | ... |
| Banco de Dados / Persistência | ... | ... | ... |
| Bibliotecas-Chave (Validação, ORM, Auth) | ... | ... | ... |
| Testes | ... | ... | ... |
| Hospedagem / Deploy | ... | ... | ... |

## 4. Decisões Arquiteturais (ADRs)
<!-- [Obrigatória — concisa no Enxuto, detalhada no Completo] -->
| ID | Decisão | Alternativas Consideradas | Motivo da Escolha e Trade-offs |
| :--- | :--- | :--- | :--- |
| ADR-01 | ... | ... | ... |

## 5. Diretrizes de Uso da Stack e Padrões Técnicos
<!-- [Obrigatória em ambos os perfis — enxuta no Enxuto / detalhada por camada no Completo] Define COMO cada tecnologia será usada na Fase 3 e o que evitar. -->
| ID | Tecnologia / Camada | Como Utilizar (Padrão Obrigatório) | O que Evitar (Anti-padrão) |
| :--- | :--- | :--- | :--- |
| DIR-01 | ... | ... | ... |

* **Organização e Separação de Camadas:** onde ficam regras de negócio (`RN-xx`), acesso a dados, interface e integrações.
* **Validação e Tratamento de Erros:** como validar entradas na fronteira e padronizar erros retornados.
* **Convenções de Código e Qualidade:** tipagem, linting/formatação e regras de nomenclatura.

## 6. Estrutura de Pastas e Componentes
<!-- [Obrigatória] Separar explicitamente o workspace SDD (fora do Git do produto) e a pasta dedicada do código-fonte (./<nome-do-repositorio>/, onde git init é inicializado). Em projetos convertidos, indicar [Baseline], [Parcial / Ajuste] ou [A Construir] em cada COMP-xx. -->
```text
<workspace-sdd>/                 # Fora do Git do produto
├── AGENTS.md / .agents/         # Governança e skills SDD
├── Docs/                        # Documentação SDD (BRD, PRD, TRD, PLANO, STATUS, sessoes, auditorias)
└── <nome-do-repositorio>/       # Repositório Git exclusivo do código-fonte (git init aqui dentro)
    ├── .git/
    ├── .gitignore
    ├── README.md                # README técnico do repositório de código
    ├── src/
    └── tests/
```

| ID | Componente / Módulo | Caminho Previsto | Responsabilidade | Origem (RF / TEL / FLX / RN) |
| :--- | :--- | :--- | :--- | :--- |
| COMP-01 | ... | `./<nome-do-repositorio>/src/...` | ... | RF-01, TEL-01, RN-01 |

## 7. Modelo de Dados e Persistência
<!-- [Obrigatória se houver persistência — omitir se o sistema não persistir dados. Em projetos convertidos, indicar se cada entidade é [Baseline], [Ajuste] ou [Nova].] -->
### ENT-01: [Nome da Entidade]
* **Campos principais:** `id`, `...` (tipo, obrigatoriedade, índices e restrições)
* **Relacionamentos:** ...
* **Regras vinculadas:** RN-xx / RF-xx

* **Arquivos, Cache e Tarefas Assíncronas (se aplicável):** ...
* **Migrações, Concorrência e Backup:** <!-- [Completo — omitir no Enxuto se não aplicável] --> ...

## 8. Contratos de API e Integrações Externas
<!-- [Obrigatória se houver APIs/Integrações — omitir se não aplicável. Em projetos convertidos, indicar se cada contrato é [Baseline], [Ajuste] ou [Novo].] -->
| ID | Tipo (Interna / Externa) | Endpoint / Serviço | Propósito | Autenticação | Contingência / Erro | Origem (RF / TEL / RN) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| INT-01 | ... | ... | ... | ... | ... | RF-01, TEL-01 |

## 9. Segurança Base Estrutural e Fronteira Pós-MVP
<!-- [Obrigatória] Definir apenas a linha de base estrutural para a v1; hardening aprofundado (VUL-xx) fica para a Fase 3.3 (/auditoria-qa). Se houver alerta de controle base na Seção 7 do dossiê de conversão, registrar a correção sem expor segredos. -->
* **Autenticação e Sessão:** ...
* **Autorização:** como a matriz de permissões (`PER-xx`) do PRD/BRD será aplicada no código.
* **Controles Base (`SEC-xx`):**
  * `SEC-01`: gestão de segredos exclusivamente via variáveis de ambiente (`.env` fora do Git dentro de `./<nome-do-repositorio>/`).
  * `SEC-02`: validação estrutural de entradas na fronteira da aplicação.
  * `SEC-03`: proteção básica de dados sensíveis e não exposição de segredos/PII em logs.
* **Escopo Reservado para Iterações Pós-Primeira Versão (Fase 3.3 — `/auditoria-qa`):** hardening avançado, varredura de vulnerabilidades (`VUL-xx`), políticas finas de proteção e auditoria aprofundada de segurança e UX após o MVP funcional.

## 10. Estratégia de Testes e Validação
<!-- [Obrigatória] Todos os comandos devem ser executados a partir de ./<nome-do-repositorio>/. -->
* **Testes Unitários:** o que será coberto (especialmente `RN-xx`).
* **Testes de Integração / E2E:** como os Critérios de Aceite BDD de sucesso e erro (**`CA-xx.x`**, incluindo cenários de **`Baseline`** contra regressão) e o *Definition of Done* de Produto (no Completo) — ou fluxos da Seção `8.4` do BRD — serão verificados.
* **Comandos padrão de verificação (em `./<nome-do-repositorio>/`):**
  * Build: `...`
  * Lint / Typecheck: `...`
  * Testes: `...`

## 11. Ambiente, Configuração, Git e Deploy
<!-- [Obrigatória — detalhada no Completo] -->
* **Repositório Git e Isolamento da Documentação:** `git init` inicializado exclusivamente dentro de `./<nome-do-repositorio>/`, ignorando `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md` e `CLAUDE.md`; `./<nome-do-repositorio>/README.md` dedicado ao código-fonte *(ou estratégia acordada caso projeto legado possua `.git/` na raiz)*.
* **Variáveis de ambiente necessárias (nomes e finalidade — NUNCA valores reais):**
  * `VAR_EXEMPLO`: finalidade da variável.
* **Como executar localmente (a partir de `./<nome-do-repositorio>/`):** passo a passo de setup e execução.
* **Estratégia de build, deploy e CI/CD:** ...

## 12. Observabilidade e Tratamento de Erros
<!-- [Completo — omitir no Enxuto] -->
* Padrão de logs estruturados, códigos de erro, healthcheck e monitoramento.

## 13. Rastreabilidade Técnica
<!-- [Completo — omitir no Enxuto] -->
| Origem (RF / RNF / TEL / RN / RT) | Componentes (`COMP-xx`) | Entidades (`ENT-xx`) | Integrações (`INT-xx`) | Diretrizes (`DIR-xx`) |
| :--- | :--- | :--- | :--- | :--- |
| RF-01 / TEL-01 | COMP-01 | ENT-01 | — | DIR-01 |

## 14. Pendências Técnicas em Aberto
<!-- [Obrigatória se houver itens — omitir se vazia] Itens marcados como Bloqueante impedem a aprovação final do TRD. -->
| ID | Pendência `[A validar]` | Criticidade (Bloqueante / Não Bloqueante) | Responsável | Impacto Técnico |
| :--- | :--- | :--- | :--- | :--- |
| PEN-01 | ... | Bloqueante | ... | ... |

## 15. Aprovação e Encaminhamento
<!-- [Obrigatória] -->
* **Aprovado por:** [Usuário] em YYYY-MM-DD
* **Sincronização com BRD/PRD:** Sem alterações necessárias | `Docs/PRD.md` e/ou `Docs/BRD.md` atualizados em YYYY-MM-DD
* **Fechamento de Lacunas de Conversão (`CONV-xx`):** Não aplicável (Projeto Novo) | Todas as `CONV-xx` de `/spec-trd` resolvidas
* **Próxima etapa:** Plano de Implantação (`/plano-implantacao` — Fase 3.1) | Auditoria de Baseline (`/auditoria-qa` — Projeto Convertido em Produção)
