---
name: churn-hotspots
description: Find the risky files in a repository by combining change frequency (churn) with complexity and co-change coupling from git history. Use when the user asks where bugs are likely, which files are risky, what to refactor first, "hotspot analysis", or where review attention should go.
---

# Churn Hotspot Analysis

Hotspots — files that change constantly AND are large/complex — are where
defects cluster. Git history already knows where they are; this skill extracts
that signal.

## Method

All analysis comes from git plumbing; no build required.

1. **Churn per file** (change frequency over the analysis window, default 12
   months or the whole history if younger):
   ```sh
   git log --since="12 months ago" --name-only --format= -- . \
     | sort | uniq -c | sort -rn | head -40
   ```
   Exclude generated/vendored paths (lockfiles, `dist/`, `vendor/`,
   `*_generated*`, `*.pb.go`) — they are noise, and including them is the #1
   way this analysis goes wrong.
2. **Size as a complexity proxy** for the top-churn files: `wc -l` is crude
   but effective; indentation depth (`grep -c '^\t\{3,\}'` or equivalent)
   separates "long but flat" from "long and nested".
3. **Score = churn × size.** Rank. The top ~10 files are the hotspots. A
   small file that changes weekly is fine; a 2,000-line file that changes
   weekly is the map of your next incident.
4. **Co-change coupling** for each top hotspot: which files appear in the
   same commits?
   ```sh
   git log --format=%H --since="12 months ago" -- <hotspot> \
     | while read c; do git show --name-only --format= $c; done \
     | sort | uniq -c | sort -rn | head
   ```
   Files that always change together but live in different modules indicate a
   hidden dependency — call those out explicitly.
5. **Ownership concentration.** `git shortlog -sn --since="12 months ago" -- <hotspot>`:
   a hotspot with a single author is a bus-factor risk; a hotspot with ten
   authors is a coordination risk. Both are worth naming.

## Output format

```markdown
# <repo> — Churn Hotspots (<window>)

| Rank | File | Changes | Lines | Why it's hot |
|---|---|---|---|---|

## Coupling findings
<hotspot → hidden co-change partners, one line each>

## Recommendations
<3-5 concrete, prioritized actions: split X, add tests around Y before
touching it, establish ownership of Z>
```

Numbers justify the ranking; the recommendations are the deliverable. Never
output the table without the "so what".
