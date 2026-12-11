# Code style

Write code with no comments. Names, types, and small functions carry the meaning a comment would.

- The only comments allowed are directives a tool reads: shebangs, `// @ts-expect-error`, `eslint-disable`, `# shellcheck disable`, and the like.
- When you rewrite a line that has a comment, drop the comment. Leave comments in code you aren't changing.
- Put explanations for the reader in the commit message or PR body.
