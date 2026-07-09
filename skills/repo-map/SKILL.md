---
name: repo-map
description: Build an architectural map of a repository for onboarding — build system, entry points, layer boundaries, key configs, and how to run it. Use when the user asks "how does this repo work", "map this codebase", "onboard me", "explain the architecture", or points at an unfamiliar repository.
---

# Repository Architecture Mapper

Produce the document a senior engineer would sketch on a whiteboard for a new
teammate: what the system is, where the seams are, and how to make it go.

## Method

Work breadth-first; never start by reading source files.

1. **Identity.** README title/first paragraph, license, latest tag. One
   sentence: what does this project do and for whom?
2. **Build system.** Detect the toolchain from marker files (`Makefile`,
   `package.json`, `go.mod`, `Cargo.toml`, `pyproject.toml`, `pom.xml`,
   `Dockerfile`, `docker-compose.yml`, `helm charts`, CI configs under
   `.github/workflows`). Extract the real commands for build / test / run /
   lint — from the files, not from guesses. Flag when README instructions
   contradict the actual scripts (it happens constantly).
3. **Entry points.** Executables and services: `main` functions, `cmd/`
   directories, `bin` entries in package.json, `[project.scripts]`,
   Dockerfile `ENTRYPOINT`s. Each entry point gets one line: name → what it
   starts.
4. **Layout and layers.** Walk the top two directory levels
   (`git ls-files | cut -d/ -f1-2 | sort -u` beats `find` — it respects the
   repo's own tracking). Group directories by role: API surface, business
   logic, storage, transport, UI, tests, tooling. Name the dependency
   direction between them if the language makes it visible (imports,
   go.mod internal packages).
5. **Configuration & external dependencies.** Env vars (grep for `getenv`
   patterns and `.env.example`), required services (databases, queues,
   cloud APIs), ports listened on.
6. **The "gotcha" pass.** Generated code that must be regenerated, ordering
   constraints between build steps, version pins (language, node), anything a
   newcomer would trip on in week one.

## Output format

```markdown
# <repo> — Architecture Map

**What it is:** <one sentence>
**Stack:** <langs, frameworks, db>  **Build:** <one-line command table ref>

## How to run it
<the 3-6 commands that actually work, verified against the build files>

## Entry points
| Binary/Service | Starts | Port |

## Layout
<annotated two-level tree, roles named, dependency direction stated>

## Configuration
<env vars + required external services>

## Gotchas
<the week-one traps>
```

Keep the whole map under ~120 lines. Precision beats coverage: a correct
build command is worth more than ten described directories.
