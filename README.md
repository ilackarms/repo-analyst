# Repo Analyst

A Claude Code plugin that turns any git repository into answers.

Point it at a repo — a local checkout or any clonable URL — and ask. Everything
runs on `git` alone: no build, no language toolchain, no API keys for the
target repo.

## What it does

| Capability | Command | Skill |
|---|---|---|
| **Release notes** between any two refs, grouped by impact, breaking changes front and center | `/repo-analyst:release-notes <repo> v1.0..v2.0` | `release-notes` |
| **Architecture map** for onboarding: build system, entry points, layers, gotchas | `/repo-analyst:repo-map <repo>` | `repo-map` |
| **Churn hotspots**: the files where bugs cluster, from change frequency × complexity × coupling | `/repo-analyst:hotspots <repo>` | `churn-hotspots` |

It also ships a `repo-analyst` subagent for deep multi-step investigations
that compose all three methodologies.

## Example prompts

```
/repo-analyst:release-notes https://github.com/solo-io/kgateway v2.0.0..v2.1.0
/repo-analyst:repo-map https://github.com/agentgateway/agentgateway
Which files in this repo are riskiest to change, and why?
What changed in the API layer since the last release?
```

## Install

**Claude Code (local):**

```sh
git clone https://github.com/ilackarms/repo-analyst
claude --plugin-dir ./repo-analyst
```

**AgentRegistry:** register it as a `Plugin` with a git source; the registry
resolves and pins the commit, scans the bundle, and serves it to harness
deployments:

```yaml
apiVersion: ar.dev/v1alpha1
kind: Plugin
metadata:
  name: repo-analyst
spec:
  title: Repo Analyst
  description: Release notes, architecture maps, and churn hotspots for any git repo.
  harnesses: ["claude-code"]
  source:
    type: git
    git:
      repository:
        url: https://github.com/ilackarms/repo-analyst
```

## Why this exists

It's a real, self-contained use case for agentic repo analysis — and a
non-trivial test fixture for plugin pipelines: it exercises manifest parsing,
skill/command/agent inventory scanning, and harness activation with content
that renders meaningfully in a marketplace UI.

## License

Apache-2.0
