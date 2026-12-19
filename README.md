# Shopify Performance Engineering

A hands-on learning laboratory for becoming an independent Shopify theme developer and Core Web Vitals engineer.

This repository is not a collection of copied snippets. It is a working record of:

- research from current official Shopify and web-performance sources;
- a reproducible local Dawn-based theme;
- original Liquid sections and snippets with explanations;
- static checks and browser-based measurements;
- audit evidence, trade-offs, and limitations.

## Current status

**Phase 1 — Shopify Liquid and Theme Development: In progress**

| Area | Status | Evidence |
| --- | --- | --- |
| Windows, Node, pnpm, Git, VS Code | Complete | [Environment record](docs/environment.md) |
| Official documentation baseline | Complete | [Reference index](docs/references.md) |
| Shopify CLI 5.2.1, pinned locally | Complete | `pnpm cli:version` |
| Dawn 16.2.0 local theme | Complete | `theme/dawn-learning` |
| First Liquid lab | Source and static checks complete; preview blocked | [Exercise](docs/phase-1/exercises/01-product-spotlight.md), [worked solution](docs/phase-1/exercises/01-product-spotlight-solution.md), [Theme Check evidence](evidence/lab-01/theme-check-lab-01.json) |
| Development-store preview | Blocked | Store URL and authorization not provided |
| Core Web Vitals measurements | Blocked | Requires a previewable storefront |

No performance result in this repository is invented, estimated, or presented as client work.

## What is here

```text
.
├── docs/
│   ├── environment.md                 # workstation, toolchain, access status
│   ├── learning-roadmap.md            # phases, tasks, gates, progress log
│   ├── references.md                  # current official sources
│   ├── measurement-protocol.md        # rules for valid performance evidence
│   ├── phase-1/
│   │   ├── liquid-foundations.md      # Liquid mental model for a frontend dev
│   │   ├── theme-architecture.md      # how a Shopify theme composes
│   │   ├── dawn-architecture.md       # Dawn 16.2.0 source walkthrough
│   │   └── exercises/
│   │       ├── 01-product-spotlight.md
│   │       └── 01-product-spotlight-solution.md
│   └── templates/
│       ├── audit-finding.md
│       └── performance-experiment.md
├── evidence/
│   ├── baseline/                      # pristine tool output before customization
│   └── lab-01/                        # Theme Check result after the first lab
├── theme/
│   └── dawn-learning/                 # Dawn 16.2.0 baseline plus custom labs
├── package.json                       # project-local, pinned Shopify CLI
└── pnpm-workspace.yaml                # pnpm build-script allowlist
```

## Requirements

- Node.js 22.12 or newer. This machine was verified with Node 26.8.1.
- pnpm 12.x. This project uses pnpm 12.4.2.
- Git 2.28 or newer. This machine has Git 2.50.1.
- Chrome for visual and performance testing.
- A Shopify development store for previewing with real store data.
- Store owner, staff, or collaborator access with the Themes permission.

Ruby is **not** required for Shopify CLI 5. Do not follow older CLI 2.x installation tutorials that install Ruby gems.

## Start here

```powershell
pnpm install
pnpm cli:version
pnpm theme:check
```

`theme:check` currently inspects 200 files and reports **0 errors and 27 warnings**. All 27 warnings are inherited from pristine Dawn 16.2.0; the two lab files add none. Read [the baseline evidence](evidence/baseline/theme-check-pristine-dawn-16.2.0.json) before treating an inherited warning as a project defect.

To preview with a development store, authenticate only when you are ready:

```powershell
pnpm exec shopify theme dev --path theme/dawn-learning --store your-store.myshopify.com
```

The first run opens a browser login. Use a development store, not a live client store. Do not push or publish until the workflow has been reviewed.

## Learning agreement

1. Research official sources before implementation.
2. Explain the concept before writing the code.
3. Build the smallest complete implementation.
4. Run a static check and a browser/runtime check where possible.
5. Record the original state, the change, and the measured outcome.
6. State limitations explicitly.
7. Prefer maintainable, accessible, server-rendered HTML over extra JavaScript.

## Roadmap

Read [docs/learning-roadmap.md](docs/learning-roadmap.md) for the full four-phase plan, completion criteria, and current assignments.

## Safety boundary

This repository does not contain store credentials. Theme commands that require authentication have not been run. No Shopify store has been Developer Md. rakib islam
