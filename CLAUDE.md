@AGENTS.md

## Regras de trabalho

- Responder em português do Brasil, frases curtas, sem travessão.
- Antes de editar, alterar ou abrir PR: plano curto (o que, onde, riscos, fora de escopo) e esperar OK. Leitura é livre.
- Uma issue por PR, com "Closes #N". O dono cria as issues e faz os merges; sugira issue com Para que serve, O que fazer, Fora desta issue, Pronto quando.
- Antes do PR: `npx tsc --noEmit`, `npx eslint src tests`, `npx vitest run tests/int` e conferir a tela no navegador.
- Guardar na memória o que a próxima conversa precisaria perguntar de novo.
- Dizer "não verificado" no que não foi verificado.

## graphify

- Com `graphify-out/graph.json`, rode `graphify query "<pergunta>"` antes de buscar ou ler código (também nos subagentes); `graphify path` e `graphify explain` para relações. `GRAPH_REPORT.md` só para visão geral.
- Em PR de código, rode `graphify update .` e inclua `graphify-out/` (diff grande é esperado). Com dois PRs abertos, atualize só após o merge.

## Arquivos externos

Mídias e documentos fora do código ficam em `~/claude-arquivos/cardapio-online/`. Consulte só quando o usuário pedir explicitamente.
