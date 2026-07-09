---
name: release-notes
description: Generate polished release notes for a git repository between two refs (tags, branches, or commits). Use when the user asks for release notes, a changelog, "what changed between", "what's new in", or a summary of a release. Works on a local checkout or a remote URL (shallow-clones it).
---

# Release Notes Generator

Produce release notes a maintainer would actually publish: grouped by impact,
written for users of the project, with breaking changes impossible to miss.

## Inputs

Expect a repository (local path or clonable URL) and a ref range. If the range
is missing, derive it: `FROM` = latest reachable tag (`git describe --tags
--abbrev=0`), `TO` = default branch HEAD. State the resolved range in the
output header so the reader knows exactly what was compared.

For a remote URL, clone shallow but with enough history to cover the range:

```sh
git clone --filter=blob:none --no-checkout <url> repo && cd repo
git fetch origin <FROM> <TO> --tags
```

## Method

1. **Collect the raw material.** Prefer merge/PR boundaries over raw commits —
   they match how maintainers think about changes:
   ```sh
   git log --merges --format='%H|%s|%b' <FROM>..<TO>
   ```
   If the repo doesn't use merge commits (squash/rebase flow), fall back to
   first-parent commits: `git log --first-parent --format='%H|%s|%b' <FROM>..<TO>`.
2. **Classify every change.** Use conventional-commit prefixes when present
   (`feat:`, `fix:`, `docs:`, `perf:`, `refactor:`, `chore:`); otherwise infer
   from the subject and touched paths (`git show --stat`). PR numbers in
   subjects (`(#123)`) become links when the remote is a known host.
3. **Hunt breaking changes explicitly.** Grep bodies for `BREAKING`,
   `!:` prefixes, and removals of public API files. A missed breaking change is
   the worst failure mode of release notes — when unsure, read the diff of the
   suspect commit before deciding.
4. **Write for the user, not the diff.** Each entry says what changed for the
   consumer of the project ("X now does Y"), not how the code changed. Drop
   pure-internal churn (CI tweaks, lint fixes) into a single "Internal" line or
   omit it.

## Output format

```markdown
# <project> <TO> — Release Notes
_Range: <FROM>..<TO> (<N> changes, <M> contributors)_

## 🚨 Breaking Changes        <!-- omit section if none; never bury -->
## ✨ Features
## 🐛 Fixes
## ⚡ Performance
## 📚 Docs & Internal          <!-- one-liners; collapse aggressively -->

## Contributors
<comma-separated @handles from git log, deduped>
```

Keep every bullet to one sentence; link PRs/commits where the host is known.
If the range is large (>150 changes), summarize themes at the top before the
sections.
