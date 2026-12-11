# Code style

Write code with no comments. Names, types, and small functions carry the meaning a comment would.

- The only comments allowed are directives a tool reads: shebangs, `// @ts-expect-error`, `eslint-disable`, `# shellcheck disable`, and the like.
- When you rewrite a line that has a comment, drop the comment. Leave comments in code you aren't changing.
- Put explanations for the reader in the commit message or PR body.

# Project layout

Give each feature its own folder, holding everything that feature owns: components, logic, styles, types, and tests.

- Code that two or more features use goes in a shared folder, such as `shared/` or `lib/`.
- Files a framework needs at a fixed path, such as Next.js `app/` routes or `vite.config.ts`, stay at that path and import from the feature folder.
- New code goes into the feature folder it belongs to, or a new one. Move existing code into feature folders only when the task asks for it.
