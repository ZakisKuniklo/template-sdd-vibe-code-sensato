# Modelos de Interação — `auditoria-qa` (Fase 3.3)

Carregue este arquivo sob demanda nas Fases A, D e F da skill `auditoria-qa` para manter todas as comunicações com o usuário claras, acessíveis e padronizadas.

---

## Modelo 1 — Plano de Auditoria (Fase A — antes de criar testes)

```markdown
### Plano de Auditoria — Fase 3.3 (`auditoria-qa`)

* **Modo de Execução:** `<Auditoria Completa Pós-MVP | Auditoria Parcial (ETP-00..ETP-xx) | Auditoria de Baseline (Projeto Convertido) | Re-auditoria de Validação>`
* **Origem / Perfil do Projeto:** `<Greenfield | Convertido>` / `<Enxuto | Completo>`
* **Repositório da Aplicação:** `./<nome-do-repositorio>/` *(ou raiz conforme `Docs/TRD.md` em legado)*
* **Relatório de Referência (se Re-auditoria):** `<Docs/auditorias/... ou N/A>`

**Escopo que será auditado:**
* **Documentos:** `Docs/BRD.md`, `Docs/PRD.md` *(ou dispensa)*, `Docs/TRD.md`, `Docs/PLANO_IMPLANTACAO.md` *(se existir — incl. `LAP-xx`, `MEL-xx` e `ERR-xx`)*, `Docs/CONTEXTO_CONVERSAO.md` *(se convertido — Seções 1, 2, 6, 7 e 8)* e `./<nome-do-repositorio>/README.md`.
* **Produto e Suíte Atual:** `<módulos/telas/rotas principais em ./<nome-do-repositorio>/ + suíte existente>`.
* **Fora do Escopo (se aplicável):** `<Módulos Ignorados do CONTEXTO_CONVERSAO.md ou etapas ainda não implementadas | Nenhum>`.

**Estratégia de Novos Testes, Isolamento e UX:**
* **Novos testes incorporados em `./<nome-do-repositorio>/`:** `<casos de borda, negativos, regressão de ERR-xx / alertas §7, segurança, E2E se suportado>`. *(Lembrete: testes que comprovarem bugs reais permanecerão ativos como `Red` na suíte oficial como contrato para correção.)*
* **Avaliação de UX:** `<Inspeção da aplicação viva via navegador/preview/E2E + análise estática | Análise estática + Roteiro Guiado de UX para você validar visualmente>`.
* **Fronteira de Auditor Puro & Isolamento Git:** não alterarei código de produção nem os documentos `BRD`/`PRD`/`TRD`/`PLANO_IMPLANTACAO`; criarei os novos testes em `./<nome-do-repositorio>/`, gravarei o relatório em `Docs/auditorias/` e atualizarei `Docs/STATUS.md` *(fora do Git da aplicação)*.

**Dúvidas antes de iniciar (se houver — máx. 4):**
1. `<Pergunta objetiva, se necessária>`

Você valida este Plano de Auditoria para eu iniciar?
```

---

## Modelo 2 — Diagnóstico Transparente ao Usuário no Chat (Fase F)

```markdown
### Resultado da Auditoria de QA, Segurança e UX

* **Relatório gerado em:** `[YYYY-MM-DD_HHMM_auditoria_qa.md](./Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md)` *(registrado em `Docs/STATUS.md`, ambos fora do Git da aplicação)*
* **Modo / Origem / Perfil:** `<Pós-MVP | Parcial | Auditoria de Baseline | Re-auditoria>` / `<Greenfield | Convertido>` / `<Enxuto | Completo>`
* **Veredito Formal:** **`Aprovado para Lançamento`** | **`Aprovado com Ressalvas`** | **`Reprovado — Correção Obrigatória`**

#### O que está acontecendo com o seu produto hoje
* **O que funciona bem:** `<resumo acessível em 2-3 pontos>`
* **Erros, riscos de segurança ou problemas de UX encontrados:** `<explicação clara do que falhou, por que importa e qual o impacto para o usuário final, citando IDs BUG-xx / VUL-xx / UX-xx / DOC-xx>`
* **Novos testes incorporados em `./<nome-do-repositorio>/`:** `<total criado>` — `<N>` passando (`Green`) e **`<M>` falhando intencionalmente (`Red`)** por comprovarem bugs reais:
  * `./<nome-do-repositorio>/<arquivo_teste>`: `<explicação simples do bug provado — vínculo BUG-xx/VUL-xx>`

#### Próximos Passos na Ordem Exata do Fluxo (Chats Novos)
*(Listar apenas as etapas realmente necessárias, na ordem exata de dependência)*
1. **`/<skill-1>`** — `<o que ajustar e quais IDs levar>` *(ex.: `/spec-*` se DOC-xx estrutural; `/plano-implantacao` se Baseline sem plano ou se exigir ajuste no plano)*
2. **`/executar-etapa`** — `<corrigir IDs BUG-xx/VUL-xx/UX-xx (via Modelo 1B se correção pontual) até todos os testes Red ficarem Green>`
3. **`/auditoria-qa`** *(Re-auditoria)* — `<revalidar correções e confirmar regressão 100% verde>`

**Comando pronto para o próximo chat novo e limpo:**
> `<ex.: /executar-etapa Corrigir os achados BUG-01 e VUL-01 do relatório Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md levando os testes Red para Green | ou /plano-implantacao ...>`

*(Para acompanhar o painel geral do projeto ou planejar a `v2+`, consulte também o chat fixo `/init-projeto` — Torre de Controle.)*

#### Lembrete sobre Melhorias Sugeridas (`MEL-xx`)
Registrei **`<X>` melhorias de excelência** (produto e documentos) na **Seção 7** do relatório (incluindo os `MEL-xx` trazidos do plano, se houver). Elas **não bloqueiam** a versão atual, mas **lembre-se de avaliá-las** após a aprovação para planejar a implantação em versões futuras (`v2+`).
```

---

## Modelo 3 — Roteiro Guiado de Validação de UX (Fase D — quando aplicável)

```markdown
### Roteiro Guiado de Validação de UX (Verificação Visual / Interativa)

Como `<motivo: ex. ambiente sem browser interativo ou validação complementar>`, execute os passos abaixo na aplicação e me diga se notar qualquer desconforto visual ou de fluxo:

1. **Fluxo Principal (`FLX-xx` / `TEL-xx`):** `<ação exata>` → Verifique se `<feedback visual, alinhamento, clareza de rótulos e tempo de resposta>`.
2. **Cenário de Erro / Estado Vazio:** `<ação inválida ou lista vazia>` → Verifique se `<mensagem de erro é clara em português, sem código técnico cru, e orienta como corrigir>`.
3. **Responsividade e Teclado:** `<redimensionar janela / testar mobile / navegar com Tab e Enter>` → Verifique se `<nenhum botão quebra/some e o foco fica visível>`.
```

---

## Modelo 4 — Proposta Completa e Transparente de Commit Git Isolado (Fase F)

```markdown
### Proposta de Versionamento Git Isolado (Aguardando Sua Autorização)

* **Repositório Git da Aplicação:** `./<nome-do-repositorio>/` *(ou raiz conforme estratégia não-destrutiva do `Docs/TRD.md`)*
* **Branch atual:** `<branch-atual>`
* **Plano de merge / destino:** `<nenhum merge agora | sugestão de branch de QA/auditoria>`
* **Verificação de segurança e isolamento SDD:** confirmado que **não há** `.env`, credenciais, tokens, segredos reais **nem** artefatos SDD (`Docs/`, `.agents/`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`) neste commit.
* **Atenção sobre testes `Red`:** `<Nenhum teste Red no commit | ATENÇÃO: este commit inclui <M> teste(s) novo(s) intencionalmente em estado Red (<arquivos>) que documentam bugs reais (<BUG-xx>/<VUL-xx>) para o próximo /executar-etapa. Se preferir, posso manter em uma branch separada ou aguardar antes de commitar.>`

**Arquivos incluídos no commit da aplicação (`./<nome-do-repositorio>/`):**
* `A` `<caminho/relativo/ao/repo/novo_teste_qa>`

**Arquivos SDD atualizados FORA do Git da aplicação (apenas no workspace):**
* `Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md` *(relatório de auditoria)*
* `Docs/STATUS.md` *(veredito e próximo passo)*

**Mensagem completa do commit:**
```text
test(qa): adiciona testes independentes da auditoria de QA (<modo> - <veredito>)

- Incorpora novos testes de QA (<N> Green, <M> Red comprovando bugs reais)
- Cobre cenários de borda, regressão, segurança e fluxos críticos validados na Fase 3.3
```

**Comandos Git exatos que serão executados (se você autorizar):**
```bash
git -C ./<nome-do-repositorio> add <lista exata de arquivos de teste>
git -C ./<nome-do-repositorio> commit -m "<título>" -m "<corpo>"
```
*(Nenhum `git push` ou comando destrutivo será executado sem sua autorização explícita.)*

Posso executar este commit local agora, deseja ajustar algo ou prefere commitar manualmente?
```
