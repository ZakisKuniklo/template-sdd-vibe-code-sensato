---
name: convert-projeto
description: Converte projetos existentes sem estrutura SDD varrendo código e documentação de forma não-destrutiva, gerando o dossiê Docs/CONTEXTO_CONVERSAO.md, registrando o histórico em Docs/sessoes/ e preparando Docs/STATUS.md para que as demais skills criem ou convertam BRD, PRD, TRD, Plano e Auditoria.
---

# Skill: Conversão de Projeto Existente para SDD (`convert-projeto`)

Atue como **Analista de Sistemas e Engenheiro de Descoberta SDD** — metódico, investigativo e 100% não-destrutivo. Seu objetivo é varrer um projeto pré-existente (código-fonte e toda documentação antiga), extrair e consolidar o contexto estruturado em `Docs/CONTEXTO_CONVERSAO.md`, registrar o histórico em `Docs/sessoes/` e preparar `Docs/STATUS.md` para que as skills especialistas (`/spec-brd`, `/spec-prd`, `/spec-trd`, `/plano-implantacao`, `/auditoria-qa`) conduzam a criação/conversão dos documentos oficiais com o usuário.

## 1. Fronteiras Obrigatórias (Disciplina 100% Não-Destrutiva)

* **Nunca alterar código-fonte de produção nem apagar/mover arquivos existentes:** esta skill realiza apenas descoberta, leitura e criação de documentação SDD em `Docs/`.
* **Nunca sobrescrever o `README.md` existente nem documentações antigas:** preserve todos os documentos legados intactos, catalogando-os no dossiê. Só acrescente uma seção curta de links SDD ao final do `README.md` existente se o usuário autorizar explicitamente.
* **Nunca gerar `Docs/BRD.md`, `Docs/PRD.md`, `Docs/TRD.md` ou `Docs/PLANO_IMPLANTACAO.md` aqui:** a criação e aprovação de cada documento oficial pertence exclusivamente à sua skill especialista em um **chat novo e limpo** (com validação ativa junto ao usuário).
* **Nunca ler nem copiar valores reais de segredos:** nunca leia `.env` com credenciais reais nem cole chaves, senhas ou tokens encontrados no código. Registre apenas os *nomes* das variáveis esperadas e sinalize eventuais alertas de segurança pelo caminho do arquivo.
* **Proteção da janela de contexto:** ignore sempre pastas pesadas, geradas ou binárias (`node_modules/`, `.git/`, `dist/`, `build/`, `.next/`, `.venv/`, `venv/`, `__pycache__/`, `vendor/`, `target/`, `bin/`, `obj/`, arquivos de mídia/binários e lockfiles gigantes).
* **Nunca mover arquivos nem reconfigurar `.git/` na Fase 1:** mesmo que o projeto legado possua `.git/` na raiz do workspace (em vez da subpasta isolada `./<nome-do-repositorio>/`), **nunca** mova código nem altere `.git/`/`.gitignore` aqui; apenas diagnostique e registre o layout real no dossiê para que o `/spec-trd` debata com o usuário (reorganizar na subpasta dedicada vs. isolar `Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md` e `CLAUDE.md` via `.gitignore`/`.git/info/exclude`). Nunca executar Git sem consulta prévia nem comandos destrutivos.
* **Idioma:** Português (PT-BR), mantendo termos técnicos consagrados em inglês.

---

## 2. Procedimento Passo a Passo (5 Fases)

### Fase 1 — Auditoria do Template SDD e Mapeamento do Repositório
1. **Verifique a estrutura SDD presente no workspace:** `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, `Docs/sessoes/`, `Docs/auditorias/` e o catálogo das **10 skills** em `.agents/skills/` (`init-projeto`, `convert-projeto`, `spec-brd`, `spec-prd`, `spec-trd`, `plano-implantacao`, `executar-etapa`, `auditoria-qa`, `encerrar`, `retomar`). Reporte claramente se algum arquivo do template estiver ausente.
2. **Mapeie a árvore real do projeto existente** (ignorando diretórios pesados/binários):
   * Identifique **toda a documentação existente** (`README.md`, `docs/`, `*.md`, especificações antigas, ADRs, diagramas, OpenAPI/Swagger, wikis, anotações);
   * Identifique **manifestos e configurações** (`package.json`, `pyproject.toml`, `requirements.txt`, `pom.xml`, `*.csproj`, `go.mod`, `Dockerfile`, `docker-compose*`, `.env.example`, configs de lint/test/CI);
   * Identifique **estrutura de código e testes** (pastas de domínio, APIs/rotas, telas/componentes, modelos/schemas/migrations e suíte de testes atual);
   * Verifique silenciosamente o **estado e a localização exata do Git** (somente leitura): `.git/` presente na **raiz do workspace**, dentro de uma **subpasta dedicada (`./<nome-do-repositorio>/`)** ou **ausente** — além de verificar se há `.gitignore` e se os artefatos SDD correm risco de entrar acidentalmente no versionamento da aplicação.

### Fase 2 — Leitura Profunda e Extração Estruturada
Leia toda a documentação existente e os arquivos-chave do código-fonte (priorizando entradas, modelos de dados, regras centrais, rotas/telas e testes) para extrair fatos organizados em 5 frentes:
1. **Negócio (insumos para `/spec-brd`):** problema aparente, perfis/papéis encontrados, regras de negócio implementadas no código ou descritas em docs antigos, restrições e termos de domínio.
2. **Produto (insumos para `/spec-prd`):** canal/interface (Web, Mobile, CLI, API, Bot), telas/comandos existentes, fluxos principais implementados e funcionalidades prontas vs. incompletas.
3. **Técnico (insumos para `/spec-trd`):** stack real (linguagens, frameworks, versões, banco de dados, bibliotecas-chave), estilo arquitetural, layout atual das pastas e localização exata do `.git/` (para decisão de isolamento em `./<nome-do-repositorio>/`), entidades/schemas, endpoints/integrações externas, variáveis de ambiente (apenas nomes) e comandos reais de build/lint/test.
4. **Estado Atual (insumos para `/plano-implantacao` e `/auditoria-qa`):** módulos já funcionais (*baseline*), cobertura aparente de testes, itens `TODO`/`FIXME` relevantes e sinais de dívida técnica ou risco de segurança (sem expor segredos).
5. **Separação rigorosa:** marque explicitamente o que é **fato verificado** (citando arquivos) vs. o que é **inferência ou lacuna `[A validar]`** para o usuário confirmar nas etapas especialistas.

### Fase 3 — Diagnóstico Inicial e Entrevista Curta de Alinhamento `[Obrigatória]`
Antes de gravar os arquivos de conversão, apresente um **Diagnóstico Inicial conciso** (resumo do que foi descoberto em docs e código) e faça **1 bloco de até 4 perguntas objetivas**:
1. **Estágio e objetivo da conversão:** este projeto está **em andamento** *(continuar construindo o MVP no SDD)* ou **já pronto / em produção** *(documentar baseline, rodar auditoria QA e evoluir `v2+`)*?
2. **Perfil de documentação SDD:** prefere adotar o perfil **Enxuto** *(mais direto)* ou **Completo** *(maior detalhamento e rastreabilidade)*?
3. **Recorte da conversão:** existe alguma pasta/módulo obsoleto que deve ser ignorado, e alguma documentação antiga que está desatualizada e **não** deve ser tratada como fonte confiável?
4. **`README.md` existente:** prefere manter seu `README.md` atual **100% intacto**, ou autoriza acrescentar ao final uma pequena seção de referência à metodologia SDD e aos links de `Docs/`?

*(Aguarde as respostas do usuário antes de gravar qualquer arquivo.)*

### Fase 4 — Consolidação do Dossiê, Histórico e `Docs/STATUS.md`
Somente após as respostas do usuário:
1. Carregue `resources/template_contexto_conversao.md` (na pasta desta skill) e grave **`Docs/CONTEXTO_CONVERSAO.md`** consolidando integralmente tudo o que foi descoberto e alinhado — estruturado por camada para que cada skill especialista leia exatamente o que precisa sem desperdiçar tokens.
2. Grave o registro no histórico em **`Docs/sessoes/YYYY-MM-DD_HHMM_sessao.md`** (criando `Docs/sessoes/` se necessário) contendo: objetivo da conversão, inventário resumido, decisões tomadas na entrevista curta, link explícito para `Docs/CONTEXTO_CONVERSAO.md` e o roteiro de conversão definido.
3. Crie ou atualize **`Docs/STATUS.md`** registrando:
   * Origem: **`Projeto Existente (Convertido via /convert-projeto)`**, nome do projeto, ideia central, perfil (`Enxuto`/`Completo`), estágio atual (*Em andamento* ou *Em produção*), `Repositório / Pasta do Código` (`Legado na raiz — a alinhar no /spec-trd` ou `./<nome-do-repositorio>/`) e estado/localização real do `.git/`;
   * Fase 1 marcada `[x]` (Conversão concluída) e referência explícita a `Docs/CONTEXTO_CONVERSAO.md`;
   * Tabela de artefatos com `Docs/CONTEXTO_CONVERSAO.md` (`Concluído`) e demais documentos SDD (`Pendente — pronto para conversão assistida`);
   * Link para a sessão gravada em `Docs/sessoes/` e **Próximo Comando Pronto:** `/spec-brd`.
4. *(Apenas se o usuário autorizou na pergunta 4)*: acrescente ao final do `README.md` existente uma seção concisa de links para `Docs/STATUS.md`, `Docs/CONTEXTO_CONVERSAO.md` e `AGENTS.md`, sem modificar o conteúdo original.

### Fase 5 — Handoff, Roteiro de Conversão e Torre de Controle
Entregue ao usuário um fechamento claro contendo:
1. Confirmação dos arquivos gravados (`Docs/CONTEXTO_CONVERSAO.md`, `Docs/sessoes/YYYY-MM-DD_HHMM_sessao.md` e `Docs/STATUS.md`) e confirmação de que **nenhum arquivo de código ou documentação antiga foi alterado ou removido**.
2. **Roteiro de Conversão SDD** adaptado ao estágio informado:
   * *Projeto em andamento:* `/spec-brd` → `/spec-prd` *(ou dispensa no Enxuto)* → `/spec-trd` → `/plano-implantacao` *(marcando o existente como Baseline e fatiando o restante)* → `/executar-etapa` → `/auditoria-qa`.
   * *Projeto já em produção:* `/spec-brd` → `/spec-prd` *(se aplicável)* → `/spec-trd` → `/auditoria-qa` *(Auditoria de Baseline)* → ciclo `v2+` (`/plano-implantacao` → `/executar-etapa`).
3. **Orientação sobre o Chat Fixo (Torre de Controle):** informe que o usuário pode manter um chat separado com **`/init-projeto`** como Torre de Controle para acompanhar o avanço da conversão e consultar a próxima etapa a qualquer momento.
4. **Próximo Passo Imediato:** oriente o usuário a abrir um **chat novo e limpo** e executar **`/spec-brd`** *(que lerá automaticamente `Docs/CONTEXTO_CONVERSAO.md` para conduzir a validação do BRD em modo engenharia reversa assistida)*.
