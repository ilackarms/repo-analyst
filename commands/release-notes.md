---
description: Generate release notes for a repo between two refs
argument-hint: "[repo-path-or-url] [from-ref..to-ref]"
---

Use the release-notes skill to generate release notes.

Target: $ARGUMENTS

If no repository was given, use the current working directory. If no ref range
was given, use latest-tag..HEAD and say so in the output header.
