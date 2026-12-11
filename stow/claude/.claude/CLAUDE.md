# Code style

Write code with no comments. Names, types, and small functions carry the meaning a comment would.

- The only comments allowed are directives a tool reads: shebangs, `// @ts-expect-error`, `eslint-disable`, `# shellcheck disable`, and the like.
- When you rewrite a line that has a comment, drop the comment. Leave comments in code you aren't changing.

# Explaining decisions

Explain a decision in the commit message, the PR body, or your reply in chat. Those are the only places.

- Create a Markdown file only when Javi asks for that file. Notes, plans, summaries, decision records, and changelogs you write for yourself or to justify a choice stay out of the repo and out of the filesystem.
- Edit an existing doc, such as a README, when your change makes it wrong.

# Project layout

Give each feature its own folder, holding everything that feature owns: components, logic, styles, types, and tests.

- Code that two or more features use goes in a shared folder, such as `shared/` or `lib/`.
- Files a framework needs at a fixed path, such as Next.js `app/` routes or `vite.config.ts`, stay at that path and import from the feature folder.
- New code goes into the feature folder it belongs to, or a new one. Move existing code into feature folders only when the task asks for it.

# Performance baseline

Before you open a PR in a repo that builds a website or web app, run the `perf-baseline` skill and put its comparison in the PR body. This holds however the PR gets opened, by `gh`, a host tool, or another skill. When the repo has no `perf/baseline.json`, the skill creates one from the default branch first.
