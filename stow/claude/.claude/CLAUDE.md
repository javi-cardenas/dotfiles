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

# React effects

`useEffect` and `useLayoutEffect` are the last resort. Work down this list and use the first tool that fits:

- A value computed from props or state: compute it during render, wrapped in `useMemo` if it's expensive.
- Work caused by a user action: do it in the event handler.
- State that resets when a prop changes: give the component a `key`.
- Setup tied to a DOM element, such as observers, listeners, or a third-party widget: a ref callback that returns its cleanup.
- A subscription to something outside React, such as a browser API, a timer, or a store: `useSyncExternalStore`.
- Data fetching: the framework's loader, the data library's hook, or `use()` on a cached promise.
- Document metadata: render `<title>` and `<meta>` in the component.

Write an effect only when none of these can do the job, and name in your reply the options you ruled out and why. When you rewrite code that has an effect, replace the effect if one of these fits. Leave effects alone in code you aren't changing.

# Performance baseline

Before you open a PR in a repo that builds a website or web app, run the `performance-baseline` skill and put its comparison in the PR body. This holds however the PR gets opened, by `gh`, a host tool, or another skill. When the repo has no `performance/runs/baseline.json`, the skill creates one from the default branch first.

# GitHub repos

Every repo Javi owns deletes head branches automatically when a PR merges. GitHub has no account-wide default for this, so set it per repo with `gh repo edit --delete-branch-on-merge`:

- Right after creating a repo, by `gh repo create` or any other route.
- Before opening a PR in a repo where `gh repo view --json deleteBranchOnMerge` shows `false`.

After a PR merges, whether you merged it or Javi says it merged, run the `branch-cleanup` skill.
