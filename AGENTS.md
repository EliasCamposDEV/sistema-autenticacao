# AGENTS.md

Convenções deste repositório para qualquer agente ou pessoa que mexa no código.

## Commits

- Assunto curto em português, no estilo do histórico (`ci: ...`, `docs: ...`, `fix: ...`), com corpo explicando por que a mudança foi feita.
- Um assunto por commit.
- Sem travessão U+2014 nas mensagens nem nos documentos. Use vírgula, dois-pontos, parênteses ou hífen.

## Antes de abrir PR

- `npm ci` e `npm test` passam. É o que o CI roda.
- `git diff --check` sem saída, para não levar espaço sobrando.

## Branch e PR

- Mudança pesada (feature, refactor, mudança de comportamento, bump de dependência major, mudança que toca vários arquivos) vai em branch própria, nunca direto na `main`.
- Mudança leve (typo, ajuste de uma linha em doc ou comentário) pode ir direto na `main`.
- Nome da branch: `tipo/descricao-curta`, com tipo em `feat`, `fix`, `docs`, `ci`, `chore` ou `refactor`. Exemplo: `feat/refresh-rotativo`.
- Fluxo:

  ```
  git switch -c feat/minha-mudanca
  # trabalho...
  git push -u origin feat/minha-mudanca
  gh pr create --fill
  gh pr merge --merge --delete-branch
  ```

- Merge só com o CI verde. Apagar a branch depois do merge.

## Push

- Não empurrar direto na `main` em mudança pesada, mesmo com teste local passando.
- Sem `git push --force` e sem reescrever histórico já enviado.
