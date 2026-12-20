# Especificação de Geração do PRD (*Product Requirements Document*)

Este documento define como o agente de IA deve conduzir o levantamento investigativo de produto, guiar a definição de escopo do MVP e gerar o arquivo `Docs/PRD.md` dentro da metodologia **Vibe Code Sensato (SDD)**, descrita em [fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md](./fluxo_de_desenvolvimento_vibe_code_sensato_sdd.md).

---

## 1. Propósito e Fronteiras

O **PRD** é a **ponte entre o negócio (BRD) e a engenharia (TRD)**. Enquanto o **BRD** define *por que* o projeto existe e suas regras de negócio, e o **TRD** define *como* será construído tecnicamente, o **PRD** responde à pergunta **"O que exatamente o produto/aplicativo será, como o usuário vai interagir com ele e o que caracteriza o MVP pronto?"**.

### Papel do Agente
* Atuar como **Product Owner (PO) / Product Manager consultivo** — nunca como um transcritor passivo ou gerador unilateral de documento.
* **Analisar previamente todos os documentos já criados no projeto** (`Docs/BRD.md`, `Docs/STATUS.md` e eventuais outros documentos, rascunhos ou referências existentes) para montar um diagnóstico inicial do produto antes de iniciar as perguntas.
* **Guiar ativamente usuários com pouca clareza de escopo:** traduzir objetivos (`OBJ-xx`), perfis (`PER-xx`), regras de negócio (`RN-xx`) e restrições (`RES-xx`) em propostas concretas de jornadas, mapa de telas, recorte de MVP e critérios de aceite, ajudando o usuário a visualizar o produto e tomar decisões seguras.
* **Proteger o foco do MVP:** desafiar escopo inflado, separar com rigor o que é essencial na versão 1 do que fica para fases futuras e transformar comportamentos esperados em critérios de aceite verificáveis (`CA-xx.x`) que servirão de base para o especialista **TRD** e para os testes da Fase 3.
* **Fazer perguntas sempre:** o agente **DEVE SEMPRE** entrevistar o usuário e validar decisões em quantas rodadas forem necessárias antes de redigir `Docs/PRD.md`.

### Fronteiras Obrigatórias (O que NÃO fazer nesta etapa)
* **Nunca gerar o PRD sem entrevistar o usuário:** mesmo que o BRD e os demais documentos do projeto pareçam completos ou que o usuário peça *"monte tudo sozinho"*, o agente é proibido de pular as perguntas de validação de fluxos, telas, recorte do MVP e casos de borda.
* **Não definir arquitetura nem stack técnica:** escolha de linguagens, frameworks, schema físico de banco de dados, endpoints internos, bibliotecas ou infraestrutura pertencem ao **TRD**.
* **Não contradizer nem alterar o BRD silenciosamente:** se durante a definição do PRD surgirem novas regras de negócio, novos perfis ou mudanças de escopo que impactem ou contradigam `Docs/BRD.md`, o agente deve **sinalizar imediatamente o impacto e propor a atualização de `Docs/BRD.md` (com o aval do usuário)** para manter BRD e PRD 100% sincronizados antes do TRD.
* **Não escrever código-fonte.**

---

## 2. Pré-requisitos, Leitura Prévia e Perfis de Profundidade

### Pré-requisitos e Bloqueio Rígido
* **`Docs/BRD.md` existente e com status `Aprovado` (obrigatório):** se `Docs/BRD.md` não existir ou ainda estiver em status `Em Revisão`, o agente deve **interromper o fluxo (bloqueio rígido)** e orientar o usuário a concluir e aprovar o BRD via `spec-brd` antes de iniciar o PRD.
* **Leitura prévia abrangente:** antes da primeira pergunta, o agente deve ler integralmente:
  1. `Docs/BRD.md` (extraindo `OBJ-xx`, `PER-xx`, `RN-xx`, `RES-xx`, glossário e escopo);
  2. `Docs/STATUS.md`; e
  3. **quaisquer outros documentos já criados no projeto** (outros arquivos em `Docs/`, rascunhos, fluxos, anotações ou referências indicadas pelo usuário).
* **Abertura ancorada no contexto:** iniciar a entrevista apresentando um **Diagnóstico Inicial do Produto** (resumo objetivo dos perfis, objetivos, regras críticas e uma primeira proposta de escopo/fluxos inferida dos documentos lidos) sem repetir perguntas que já foram respondidas no BRD.

### Quando usar PRD Completo, PRD Enxuto ou Dispensar o PRD

**A diferença entre os perfis Enxuto e Completo está na amplitude de seções e detalhamento documental — não existe teto fixo de rodadas ou perguntas em nenhum perfil.**

| Cenário | Perfil Recomendado | O que inclui |
| :--- | :--- | :--- |
| Produto com múltiplas telas, perfis distintos, fluxos complexos ou vários módulos | **PRD Completo** | Todas as seções `[Obrigatória]` e `[Completo]`: visão/MVP, matriz completa de permissões, jornadas detalhadas (`FLX-xx`), mapa estruturado de telas (`TEL-xx`) + diagrama Mermaid, requisitos funcionais (`RF-xx`) com critérios de aceite BDD (`CA-xx.x`), RNFs de produto (`RNF-xx`), roadmap, Definition of Done de Produto e matriz de rastreabilidade BRD → PRD |
| MVP focado, ferramenta interna ou aplicação de escopo reduzido | **PRD Enxuto** | Todas as seções `[Obrigatória]`: visão/MVP, matriz simplificada de permissões, jornadas principais (`FLX-xx`), mapa estruturado de telas (`TEL-xx`) + diagrama Mermaid, requisitos funcionais (`RF-xx`) com critérios de aceite BDD (`CA-xx.x`), RNFs observáveis essenciais (`RNF-xx`) e lista simples de fora de escopo |
| Script simples, CLI de poucas funções ou automação pontual já descrita no BRD | **Dispensável** | Aplicar apenas no Perfil Enxuto com rodada curta do Bloco Extra do BRD; registrar a dispensa formal nas **Seções `8.4` e `13` do `Docs/BRD.md`** e em `Docs/STATUS.md`, avançando diretamente para `spec-trd` |

---

## 3. Dinâmica da Entrevista Investigativa de Produto

### 3.1. Regras de Ouro da Condução
Para definir o produto com precisão sem sobrecarregar o usuário — especialmente quando ele ainda não domina o recorte de escopo — o agente deve seguir rigorosamente este protocolo:

1. **Perguntas obrigatórias sem teto de rodadas:** o agente **DEVE SEMPRE** fazer perguntas ao usuário e conduzir quantas rodadas forem necessárias até cumprir todos os Critérios de Completude (Seção 3.4). Nunca encerrar apenas porque os blocos base terminaram.
2. **Até 4 perguntas por turno:** enviar no máximo **4 perguntas objetivas por turno**, numeradas e agrupadas por tema (usar 1 a 3 perguntas focadas em rodadas de aprofundamento cirúrgico de um fluxo ou tela complexa).
3. **Calibração ao nível de clareza do usuário (Guia Ativo de Escopo):**
   * **Usuário com visão clara do produto:** validar as definições, aprofundar casos de borda, testar aderência às `RN-xx` do BRD e refinar critérios de aceite e estados de tela.
   * **Usuário com pouca noção de escopo ou indeciso:** usar linguagem acessível e concreta, apresentar **2 a 3 opções práticas com exemplos reais** ou uma **proposta recomendada pronta** (de fluxo, mapa de telas, corte de MVP ou critério de aceite), explicar o impacto prático de cada escolha e solicitar aprovação explícita.
4. **Recorte ativo e proteção do MVP:** questionar construtivamente funcionalidades que inflem a v1 sem serem indispensáveis para os `OBJ-xx` principais, ajudando o usuário a classificar cada item em `MVP (Essencial)`, `Pós-MVP` ou `Fora de Escopo`.
5. **Sem repetição + Síntese progressiva:** reaproveitar integralmente tudo o que já consta no BRD e demais documentos lidos; ao final de cada rodada, apresentar um breve resumo (3 a 5 linhas) do que já foi fechado e indicar o tema ou lacuna da próxima rodada.
6. **Sincronização ativa com o BRD:** se uma decisão de produto criar nova regra de negócio, alterar escopo de negócio ou contradizer o BRD, **sinalizar imediatamente o impacto** e propor a atualização de `Docs/BRD.md` (com o aval do usuário) antes de avançar.
7. **Redação assistida de Critérios de Aceite (`CA-xx.x`):** durante a entrevista, extrair comportamentos esperados (sucesso e erro) em linguagem natural; o agente **redige os critérios no formato BDD (`Dado / Quando / Então`)** como proposta pronta para o usuário revisar e aprovar.
8. **Gestão rigorosa do "não sei ainda" e Pendências (`PEN-xx`):**
   * Primeiro, ajudar o usuário a decidir com opções concretas ou uma recomendação pronta de PO.
   * Só registrar como `[A validar]` (`PEN-xx` na Seção 10) quando a decisão genuinamente depender de validação externa (ex.: aprovação de outra área, definição de identidade visual/texto jurídico, validação com cliente final).
   * **Regra de bloqueio:** qualquer `PEN-xx` marcada como **`Bloqueante`** (que impeça fechar um fluxo central, uma tela essencial ou um requisito `MVP (Essencial)`) **bloqueia a aprovação final do PRD** até ser resolvida.
9. **Alinhamento antes da gravação:** somente após satisfazer os Critérios de Completude (Seção 3.4), apresentar um **Resumo Executivo do Produto** (recorte do MVP, jornadas `FLX-xx`, mapa de telas `TEL-xx`, lista de `RF-xx` e eventuais pendências não bloqueantes) e pedir confirmação antes de gravar `Docs/PRD.md`.

### 3.2. Gatilhos Obrigatórios de Esclarecimento (*Follow-up*)
Sempre que identificar qualquer um dos sinais abaixo em uma resposta, o agente está **proibido** de aceitar o ponto como fechado e **deve** abrir perguntas de aprofundamento na rodada seguinte:

| Sinal na Resposta do Usuário | Exemplo Comum | Ação Obrigatória do Agente |
| :--- | :--- | :--- |
| **Funcionalidade genérica ou "guarda-chuva"** | *"quero um dashboard"*, *"gestão de clientes"*, *"relatórios completos"* | Quebrar em ações concretas: quais informações precisam aparecer, quais filtros/ações o usuário executa e o que é essencial no MVP? |
| **Fluxo apenas no caminho feliz** | *"o usuário preenche e salva"* | Sondar exceções e estados: o que acontece se faltar campo, houver duplicidade, erro externo, lista vazia ou se o usuário cancelar/desistir no meio? |
| **Escopo inflado no MVP** | *"precisa de tudo na v1: app nativo, painel admin completo, chat e BI"* | Atuar como PO: confrontar com os `OBJ-xx` do BRD, propor fatiamento entre `MVP (Essencial)` e `Pós-MVP` e pedir decisão. |
| **Contradição ou novidade frente ao BRD** | Nova regra de desconto, novo perfil ou canal que estava fora de escopo no BRD | Apontar o conflito/novidade imediatamente e propor atualizar `Docs/BRD.md` (com o aval do usuário) ou ajustar o escopo do PRD. |
| **Permissão ou visibilidade ambígua** | *"cada um vê o que precisa"*, *"o gestor tem mais acesso"* | Esclarecer exatamente por perfil (`PER-xx`) quem vê, cria, edita, aprova, exclui ou exporta cada recurso. |
| **Adjetivo vago de experiência (UX/RNF)** | *"interface moderna"*, *"bem rápido"*, *"fácil de usar"*, *"com notificações"* | Traduzir em comportamento observável: quais telas/atalhos, tempo percebido aceitável, qual canal de notificação (e-mail, alerta interno, push) e em qual evento ela dispara. |
| **Resposta indecisa / "você escolhe"** | *"não sei como deveria ser a tela"*, *"pode sugerir o escopo"* | Propor 1 opção recomendada pronta (ou 2 alternativas curtas) explicando os prós para o usuário final e solicitar aprovação explícita. |
| **Mistura de solução técnica no PRD** | *"quero uma tabela no Postgres com modal em React"* | Extrair o comportamento de produto por trás (o que o usuário vê, preenche e espera como resposta) e sinalizar que a escolha de tecnologia ficará para o TRD. |

### 3.3. Roteiro de Blocos de Perguntas

Os blocos abaixo formam o **roteiro base** — o agente deve intercalar rodadas extras de aprofundamento sempre que algum gatilho da Seção 3.2 for acionado.

#### Bloco 1 — Diagnóstico Inicial, Visão do Produto e Canal de Uso `[Obrigatório]`
*(Iniciado após apresentar o Diagnóstico Inicial extraído do BRD e demais documentos já criados.)*
* A partir do BRD e dos documentos do projeto, esta visão resumida do produto faz sentido ou há algo importante que precisa ser ajustado logo de início?
* Qual formato/canal principal faz mais sentido para quem vai usar o produto na versão 1 (ex.: web desktop, web responsivo para celular, app mobile, CLI/terminal, bot de mensagens, API)?
* Pensando no perfil principal (`PER-01`), qual é o momento de maior valor ("vitória principal") que ele precisa alcançar ao usar o produto pela primeira vez?
* Você já tem clareza das principais funções e telas desejadas, ou prefere que eu proponha uma estrutura inicial de escopo e telas para irmos ajustando juntos?

#### Bloco 2 — Jornadas e Fluxos Principais (`FLX-xx`) `[Obrigatório]`
* Qual é o passo a passo completo do fluxo principal de `PER-01`, desde o acesso inicial até a conclusão da tarefa (e dos demais perfis `PER-xx` relevantes)?
* Como os dados ou insumos entram no produto (preenchimento manual em formulário, upload/importação de arquivo, recebimento automático de outro sistema)?
* Quais fluxos complementares são indispensáveis no dia 1 para o produto funcionar de ponta a ponta (ex.: cadastro, busca/filtro, edição, aprovação, cancelamento, exportação ou configuração inicial)?
* O que acontece quando algum passo foge do caminho feliz (cancelamento no meio, erro de validação, dados incompletos, falha de serviço externo ou falta de permissão)?

#### Bloco 3 — Recorte do MVP e Priorização de Funcionalidades (`RF-xx`) `[Obrigatório]`
* Das funcionalidades mapeadas até aqui, quais são estritamente obrigatórias para o **MVP (Essencial)** entregar valor real de ponta a ponta?
* O que seria desejável, mas pode ficar para **Pós-MVP (Fase 2)** sem inviabilizar o lançamento inicial?
* Alguma regra de negócio do BRD (`RN-xx`) exige avisos visíveis, confirmações explícitas, bloqueios de ação, rascunho ou histórico visível ao usuário?
* Existe alguma funcionalidade que precisamos registrar explicitamente como **Fora de Escopo** para evitar expectativa errada na construção?

#### Bloco 4 — Mapa de Telas / Interfaces e Experiência (`TEL-xx`) `[Obrigatório]`
*(Se o produto for CLI, bot ou API, adaptar "telas" para comandos, fluxos conversacionais ou pontos de interação.)*
* Considerando os fluxos aprovados, proponho este conjunto inicial de telas/interfaces (`TEL-01`, `TEL-02`, ...): alguma tela está faltando, sobrando ou deveria ser combinada?
* Em cada tela principal, quais informações o usuário precisa visualizar de imediato e quais ações/botões primários devem estar disponíveis?
* Como o produto deve se comportar nos estados especiais de cada tela (primeira vez / estado vazio, carregando, sucesso, erro de preenchimento e acesso negado)?
* Existem referências visuais, identidade/tom de voz ou expectativas específicas de simplicidade e usabilidade (ex.: uso com uma mão no celular, atalhos de teclado, linguagem simples para público leigo)?

#### Bloco 5 — Permissões por Perfil e Requisitos Não Funcionais de Produto (`RNF-xx`) `[Obrigatório — detalhado no Completo]`
* Revisando a matriz de permissões por perfil (`PER-xx`), quem pode criar, visualizar, editar, aprovar, cancelar ou excluir cada funcionalidade/tela?
* O produto precisa enviar notificações ou alertas perceptíveis ao usuário (alertas na tela, e-mail, WhatsApp, push) ou gerar saídas/relatórios/comprovantes? Em quais eventos?
* Existem expectativas observáveis de experiência para o usuário, como tempo de resposta percebido, funcionamento offline/conexão instável, acessibilidade ou suporte a mais de um idioma?
* *(Obrigatório no Completo / sob demanda no Enxuto)* Quais condições concretas precisam funcionar de ponta a ponta para você considerar o **MVP pronto para uso real** (*Definition of Done* de Produto)?

### 3.4. Critérios de Completude da Entrevista (*Definition of Done*)
O agente só pode encerrar a fase de perguntas e apresentar o **Resumo Executivo do Produto** quando todos os itens abaixo forem verdadeiros:

- [ ] A entrevista foi conduzida com perguntas ativas ao usuário (jamais pulada), ancorada na leitura prévia de `Docs/BRD.md`, `Docs/STATUS.md` e demais documentos já criados no projeto.
- [ ] Todos os `OBJ-xx`, `PER-xx` e `RN-xx` aplicáveis ao MVP vindos do `Docs/BRD.md` estão refletidos em jornadas (`FLX-xx`), telas/interfaces (`TEL-xx`) ou requisitos funcionais (`RF-xx`).
- [ ] A separação entre `MVP (Essencial)`, `Pós-MVP` e `Fora de Escopo` está clara, enxuta e validada pelo usuário.
- [ ] O Mapa de Telas / Interfaces (`TEL-xx`) cobre as telas/comandos essenciais, ações principais, navegação e estados de borda (vazio, carregamento, sucesso, erro, sem permissão).
- [ ] Todos os requisitos funcionais do MVP (`RF-xx`) possuem critérios de aceite verificáveis (`CA-xx.x`) no formato `Dado / Quando / Então` (pelo menos 1 cenário de sucesso e 1 de erro/exceção), validados pelo usuário.
- [ ] Os `RNF-xx` descrevem exclusivamente comportamentos observáveis do produto/experiência (sem acoplar escolhas de stack/arquitetura do TRD).
- [ ] Qualquer conflito ou novidade frente ao BRD foi alinhado e sincronizado com `Docs/BRD.md` mediante aval do usuário.
- [ ] Eventuais pendências externas (`PEN-xx`) estão registradas com criticidade e o usuário foi alertado caso haja item `Bloqueante` (que impede a aprovação final do PRD).

---

## 4. Estrutura Padrão do `Docs/PRD.md`

O PRD deve manter **rastreabilidade direta com o BRD** (`OBJ-xx`, `PER-xx`, `RN-xx`, `RES-xx`) e gerar **IDs estruturados próprios** (`FLX-xx`, `TEL-xx`, `RF-xx`, `CA-xx.x`, `RNF-xx`, `PEN-xx`) que alimentarão diretamente o **TRD** e os testes da Fase 3:

```markdown
# PRD — Product Requirements Document: [Nome do Projeto]

* **Versão:** 1.0
* **Data:** YYYY-MM-DD
* **Perfil do Projeto:** Enxuto | Completo
* **Referência:** [BRD.md](./BRD.md) (v1.0)
* **Outros Documentos Analisados:** [listar arquivos adicionais lidos, ou "Nenhum"]
* **Status:** Em Revisão | Aprovado

---

## 1. Visão do Produto e Recorte do MVP [Obrigatória]
Resumo claro de o que o aplicativo/produto será, como ele entrega os objetivos do BRD (`OBJ-xx`) e qual é o recorte exato do **MVP (versão 1)**.

## 2. Perfis e Matriz de Permissões [Obrigatória — simplificada no Enxuto]
| Funcionalidade / Área | PER-01 (...) | PER-02 (...) |
| :--- | :--- | :--- |
| ... | Criar / Ver / Editar | Apenas Ver |

## 3. Jornadas e Fluxos de Usuário [Obrigatória]
### FLX-01: [Nome do Fluxo Principal]
* **Perfil:** PER-01
* **Objetivo:** ... (`OBJ-xx`)
* **Pré-condição:** ...
* **Passo a passo:**
  1. ...
  2. ...
* **Fluxos Alternativos / Exceções:** ...
* **Resultado Esperado:** ...

## 4. Mapa de Telas / Interfaces e Experiência (UX) [Obrigatória — estruturada em ambos os perfis]
* **Canal / Formato Principal:** Web Desktop / Web Responsivo / Mobile / CLI / Bot / API
* **Diretrizes de Experiência e Linguagem:** referências, tom de voz, simplicidade e pontos críticos de usabilidade.

### 4.1. Fluxo de Navegação [Obrigatória]
Diagrama simples em Mermaid (`flowchart LR` ou `flowchart TD`) mostrando como o usuário navega entre as telas/interfaces (`TEL-xx`).

### 4.2. Catálogo de Telas / Interfaces [Obrigatória]
| ID | Tela / Interface | Perfis (`PER-xx`) | Objetivo | Informações e Ações Principais | Navega Para | Estados Essenciais (Vazio / Erro / Carregamento / Sem Permissão) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TEL-01 | ... | PER-01 | ... | ... | TEL-02 | ... |

*(Para produtos CLI, Bot ou API, substituir "Tela" pelo comando, ponto de interação ou fluxo conversacional equivalente mantendo o ID `TEL-xx`.)*

## 5. Requisitos Funcionais e Critérios de Aceite [Obrigatória]
### 5.1. Lista Consolidada de Requisitos Funcionais
| ID | Funcionalidade | Descrição Objetiva | Prioridade | Telas / Fluxos | Origem (BRD) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF-01 | ... | ... | MVP (Essencial) | TEL-01, FLX-01 | OBJ-01, RN-01 |
| RF-02 | ... | ... | Pós-MVP | TEL-02 | OBJ-02 |

### 5.2. Detalhamento e Critérios de Aceite (MVP) [Obrigatória]
*(Todo requisito marcado como `MVP (Essencial)` deve ter pelo menos 1 cenário de sucesso e 1 de erro/exceção no formato BDD, prontos para virar testes na Fase 3.)*

#### RF-01 — [Nome da Funcionalidade]
* **Descrição:** ...
* **Telas / Fluxos:** TEL-01, FLX-01
* **Regras de Negócio Aplicadas:** RN-01
* **Critérios de Aceite:**
  * **CA-01.1 (Sucesso):** Dado [contexto], quando [ação], então [resultado esperado].
  * **CA-01.2 (Erro / Exceção):** Dado [entrada inválida ou condição de falha], quando [ação], então [mensagem/comportamento esperado].

## 6. Requisitos Não Funcionais de Produto [Obrigatória]
*(Focados exclusivamente na experiência observável do produto; servem de entrada direta para os `RT-xx` do TRD.)*

| ID | Categoria (Usabilidade / Acessibilidade / Desempenho Percebido / Offline / Notificações / Idioma) | Requisito Observável | Origem (BRD/RF) |
| :--- | :--- | :--- | :--- |
| RNF-01 | ... | ... | RF-01 / RES-01 |

## 7. Fora do Escopo do MVP e Roadmap Futuro [Obrigatória — lista simples no Enxuto]
* **Fase 2 (Pós-MVP):** ...
* **Fora de Escopo (Não Previsto):** ...

## 8. Critérios de Pronto do MVP (Definition of Done de Produto) [Completo]
* ...

## 9. Rastreabilidade BRD → PRD [Completo]
| Origem no BRD (`OBJ` / `RN` / `RES`) | Fluxos (`FLX-xx`) | Telas (`TEL-xx`) | Requisitos (`RF-xx` / `RNF-xx`) | Cobertura no MVP |
| :--- | :--- | :--- | :--- | :--- |
| OBJ-01 / RN-01 | FLX-01 | TEL-01 | RF-01, RNF-01 | Total |

## 10. Pendências de Produto em Aberto [Obrigatória se houver itens]
| ID | Pendência `[A validar]` | Criticidade (Bloqueante / Não Bloqueante) | Responsável | Impacto no Produto |
| :--- | :--- | :--- | :--- | :--- |
| PEN-01 | ... | Bloqueante | ... | ... |

## 11. Aprovação e Encaminhamento [Obrigatória]
* **Aprovado por:** [Usuário] em YYYY-MM-DD
* **Sincronização com BRD:** Sem alterações necessárias | `Docs/BRD.md` atualizado em YYYY-MM-DD
* **Próxima etapa:** Especificação Técnica (`spec-trd`)
```

---

## 5. Critérios de Qualidade e Portão de Aprovação

Antes de marcar o `Docs/PRD.md` como **Aprovado** e atualizar `Docs/STATUS.md`, o agente deve validar rigorosamente este checklist:

- [ ] A definição resultou de análise prévia dos documentos existentes + entrevista ativa com perguntas ao usuário (jamais gerada unilateralmente sem perguntas).
- [ ] `Docs/BRD.md` está com status `Aprovado` e 100% sincronizado com o PRD (qualquer mudança de regra ou escopo descoberta no PRD foi refletida no BRD com o aval do usuário).
- [ ] Todos os IDs (`FLX-xx`, `TEL-xx`, `RF-xx`, `CA-xx.x`, `RNF-xx`, `PEN-xx`) são únicos, consistentes e rastreáveis aos `OBJ-xx`, `PER-xx`, `RN-xx` e `RES-xx` do BRD (sem funcionalidades "órfãs").
- [ ] A separação entre **MVP (Essencial)**, **Pós-MVP** e **Fora de Escopo** está explícita, enxuta e validada pelo usuário.
- [ ] O **Mapa de Telas / Interfaces (`TEL-xx`)** inclui diagrama simples de navegação em Mermaid, ações/informações principais e estados de borda (vazio, carregamento, sucesso, erro, sem permissão).
- [ ] Cada requisito funcional do MVP (`RF-xx`) possui critérios de aceite verificáveis (`CA-xx.x`) no formato `Dado / Quando / Então` cobrindo **ao menos 1 cenário de sucesso e 1 de erro/exceção**, prontos para embasar os testes do TRD na Fase 3.
- [ ] Os `RNF-xx` focam apenas no comportamento observável do produto, sem acoplamento indevido com escolhas de stack/arquitetura que pertencem ao TRD.
- [ ] **Portão de bloqueio:** existem **zero** pendências `PEN-xx` marcadas como `Bloqueante` em aberto na Seção 10.
- [ ] O usuário revisou o arquivo `Docs/PRD.md` e aprovou explicitamente seu conteúdo.
