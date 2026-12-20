# Modelos de Interação — `auditoria-qa` (Fase 3.3)

Carregue este arquivo sob demanda nas Fases A, D e F da skill `auditoria-qa` para manter todas as comunicações com o usuário claras, acessíveis e padronizadas.

---

## Modelo 1 — Plano de Auditoria (Fase A — antes de criar testes)

```markdown
### Plano de Auditoria — Fase 3.3 (`auditoria-qa`)

* **Modo de Execução:** `<Auditoria Completa Pós-MVP | Auditoria Parcial (ETP-00..ETP-xx) | Re-auditoria de Validação>`
* **Perfil do Projeto:** `<Enxuto | Completo>`
* **Relatório de Referência (se Re-auditoria):** `<Docs/auditorias/... ou N/A>`

**Escopo que será auditado:**
* **Documentos:** `Docs/BRD.md`, `Docs/PRD.md` *(ou dispensa)*, `Docs/TRD.md`, `Docs/PLANO_IMPLANTACAO.md` (incluindo `LAP-xx`, `MEL-xx` e `ERR-xx`), `README.md`.
* **Produto e Suíte Atual:** `<módulos/telas/rotas principais + suíte de testes existente>`.

**Estratégia de Novos Testes e UX:**
* **Novos testes incorporados:** `<casos de borda, negativos, regressão de ERR-xx, segurança, E2E se suportado>`. *(Lembrete: testes que comprovarem bugs reais permanecerão ativos como `Red` na suíte oficial como contrato para correção.)*
* **Avaliação de UX:** `<Inspeção da aplicação viva via navegador/preview/E2E + análise estática | Análise estática + Roteiro Guiado de UX para você validar visualmente>`.
* **Fronteira de Auditor Puro:** não alterarei código de produção nem os documentos `BRD`/`PRD`/`TRD`/`PLANO_IMPLANTACAO`; criarei os novos testes, o relatório em `Docs/auditorias/` e atualizarei `Docs/STATUS.md`.

**Dúvidas antes de iniciar (se houver — máx. 4):**
1. `<Pergunta objetiva, se necessária>`

Você valida este Plano de Auditoria para eu iniciar?
```

---

## Modelo 2 — Diagnóstico Transparente ao Usuário no Chat (Fase F)

```markdown
### Resultado da Auditoria de QA, Segurança e UX

* **Relatório gerado em:** `[YYYY-MM-DD_HHMM_auditoria_qa.md](./Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md)` *(também registrado em `Docs/STATUS.md`)*
* **Modo / Perfil:** `<Pós-MVP | Parcial | Re-auditoria>` / `<Enxuto | Completo>`
* **Veredito Formal:** **`Aprovado para Lançamento`** | **`Aprovado com Ressalvas`** | **`Reprovado — Correção Obrigatória`**

#### O que está acontecendo com o seu produto hoje
* **O que funciona bem:** `<resumo acessível em 2-3 pontos>`
* **Erros, riscos de segurança ou problemas de UX encontrados:** `<explicação clara do que falhou, por que importa e qual o impacto para o usuário final, citando IDs BUG-xx / VUL-xx / UX-xx / DOC-xx>`
* **Novos testes incorporados ao projeto:** `<total criado>` — `<N>` passando (`Green`) e **`<M>` falhando intencionalmente (`Red`)** por comprovarem bugs reais:
  * `<arquivo_teste>`: `<explicação simples do bug provado — vínculo BUG-xx/VUL-xx>`

#### Próximos Passos na Ordem Exata do Fluxo
*(Listar apenas as etapas realmente necessárias, na ordem exata de dependência)*
1. **`/<skill-1>`** — `<o que ajustar e quais IDs levar>` *(ex.: somente se houver ajuste documental/no plano)*
2. **`/executar-etapa`** — `<corrigir IDs BUG-xx/VUL-xx/UX-xx até todos os testes Red ficarem Green>`
3. **`/auditoria-qa`** *(Re-auditoria)* — `<revalidar correções e confirmar regressão 100% verde>`

#### Lembrete sobre Melhorias Sugeridas (`MEL-xx`)
Registrei **`<X>` melhorias de excelência** (produto e documentos) na **Seção 7** do relatório (incluindo os `MEL-xx` trazidos do plano). Elas **não bloqueiam** o MVP, mas **lembre-se de avaliá-las** após a aprovação para planejar a implantação em versões futuras (`v2+`).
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

## Modelo 4 — Proposta Completa e Transparente de Commit Git (Fase F)

```markdown
### Proposta de Versionamento Git (Aguardando Sua Autorização)

* **Branch atual:** `<branch-atual>`
* **Plano de merge / destino:** `<nenhum merge agora | sugestão de branch de QA/auditoria>`
* **Verificação de segurança:** confirmado que **não há** `.env`, credenciais, tokens ou segredos reais no commit.
* **Atenção sobre testes `Red`:** `<Nenhum teste Red no commit | ATENÇÃO: este commit inclui <M> teste(s) novo(s) intencionalmente em estado Red (<arquivos>) que documentam bugs reais (<BUG-xx>) para o próximo /executar-etapa. Se preferir, posso manter em uma branch separada ou aguardar antes de commitar.>`

**Arquivos incluídos:**
* `A` `<caminho/novo_teste_qa>`
* `A` `Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md`
* `M` `Docs/STATUS.md`

**Mensagem completa do commit:**
```text
test(qa): adiciona auditoria de QA, segurança e UX (<modo> - <veredito>)

- Incorpora novos testes independentes de QA (<N> Green, <M> Red comprovando bugs reais)
- Registra relatório completo em Docs/auditorias/YYYY-MM-DD_HHMM_auditoria_qa.md
- Atualiza Docs/STATUS.md com veredito e plano ordenado de retorno ao fluxo
```

**Comandos Git exatos que serão executados (se você autorizar):**
```bash
git add <lista exata de arquivos>
git commit -m "<título>" -m "<corpo>"
```
*(Nenhum `git push` ou comando destrutivo será executado sem sua autorização explícita.)*

Posso executar este commit local agora, deseja ajustar algo ou prefere commitar manualmente?
```
