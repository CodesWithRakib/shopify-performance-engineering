# Learning roadmap and progress tracker

Last updated: 2026-12-04  
Current phase: **Phase 1 — Shopify Liquid and Theme Development**

## North star

The goal is independent capability, not accumulated AI output. By the end of this roadmap I should be able to:

- read an unfamiliar Shopify theme and explain its render path;
- build reusable, accessible, merchant-editable sections without copying undisclosed code;
- diagnose TTFB, LCP, CLS, and INP problems in a Shopify storefront;
- separate theme problems from app, image, font, and platform problems;
- run a repeatable audit and defend each recommendation with evidence;
- distinguish lab measurements, field data, demo experiments, and client results;
- explain which changes are safe, risky, or not worth doing.

## Status legend

| Status | Meaning |
| --- | --- |
| Not Started | No work has begun. |
| In Progress | Work is underway; not yet accepted. |
| Completed | Deliverable exists and its completion gate has passed. |
| Blocked | Progress needs a decision, credential, access, or external dependency. |

## Current position

| Area | Status | Notes |
| --- | --- | --- |
| Phase 1: Liquid and theme development | In Progress | Environment, Dawn scaffold, and lab 01 static gate complete; storefront preview blocked |
| Phase 2: Core Web Vitals | Not Started | Requires a previewable store and baseline page set |
| Phase 3: Performance audit | Not Started | Depends on Phase 2 measurement discipline |
| Phase 4: Portfolio projects | Not Started | Depends on Phase 1 output and Phase 2/3 evidence |

## Phase 1 — Shopify Liquid and Theme Development

**Target: weeks 1–2.** Timebox is a guide, not a reason to lower the completion standard.

### Phase 1 completion gate

Phase 1 is complete only when all of the following are true:

1. I can trace a storefront request from `layout/theme.liquid` through a JSON template, section, block, and snippet without notes.
2. I can build a new section with settings, blocks, presets, responsive CSS, and app-block awareness.
3. I can explain why `render` is preferred over `include` and demonstrate scoped parameters.
4. I can use metafields and metaobjects without placing expensive lookups inside avoidable loops.
5. I can use `image_url` and `image_tag` correctly for responsive delivery.
6. I can localize customer-facing text with Shopify's translation system.
7. My new theme files produce no Theme Check errors or warnings.
8. I can preview and test the result on a Shopify development store.
9. I can complete the Phase 1 assessment at 80% or higher and explain every missed answer.
10. My notes record limitations and remaining uncertainty.

### Phase 1 work breakdown

| ID | Task | Status | Deliverable / completion evidence |
| --- | --- | --- | --- |
| P1-01 | Inspect workstation; verify Node, pnpm, Git, browser, editor | Completed | `docs/environment.md`; command versions captured |
| P1-02 | Install and verify Shopify CLI; pin project version | Completed | CLI 5.2.1 verified locally |
| P1-03 | Research official Liquid, CLI, theme architecture, and Dawn sources | Completed | `docs/references.md` with access date |
| P1-04 | Scaffold Dawn-based learning theme at a stable tag | Completed | Dawn v16.2.0, commit `5b0862a`; pristine Theme Check baseline captured |
| P1-05 | Study Liquid syntax, objects, tags, filters, variables, scope | In Progress | `docs/phase-1/liquid-foundations.md`; exercise and solution notes available |
| P1-06 | Study layout, JSON templates, sections, blocks, section groups, snippets | In Progress | `docs/phase-1/theme-architecture.md` |
| P1-07 | Study `settings_schema.json`, section schema, settings data, translations | Not Started | Settings lab and schema notes |
| P1-08 | Study metafields and metaobjects; test Liquid access safely | Not Started | Metaobject-backed component on dev store |
| P1-09 | Study Dawn 16.2.0 architecture and conventions | In Progress | `docs/phase-1/dawn-architecture.md` |
| P1-10 | Build first Liquid lab: product spotlight section and card snippet | Completed | Section and snippet implemented; exercise and worked solution written; 0 new Theme Check issues; runtime acceptance tracked by P1-11/P1-12 |
| P1-11 | Preview on a development store; fix runtime and visual issues | Blocked | Needs store URL and authorization |
| P1-12 | Accessibility and responsive review with keyboard, zoom, and screen reader | Blocked | Needs preview; screen reader setup also required |
| P1-13 | Build a second, more advanced reusable section with app block support | Not Started | New section plus editor test notes |
| P1-14 | Phase 1 assessment and retrospective | Not Started | Written answers, score, remediation notes |

### Phase 1 concepts to master

#### Shopify platform and workflow

- Storefront request lifecycle and where Liquid runs.
- Development stores, collaboration access, preview themes, and published themes.
- Theme limits: JSON templates, sections per template, blocks per section, theme block files, nesting depth.
- Git-based workflow and how to avoid overwriting merchant/editor settings.
- Why a development theme lasts only seven days after inactivity, and why preview links need care.

#### Liquid

- `{{ output }}` versus `{% logic %}`.
- Six data types: string, number, boolean, nil, array, empty drop.
- Truthiness: only `nil` and `false` are falsy; empty strings and zero are truthy.
- Dot notation, bracket notation, handles, and nil-safe access.
- Tags: `if`, `unless`, `case`, `for`, `assign`, `capture`, `render`, `liquid`, `style`, `stylesheet`, `schema`.
- Filters used in this phase: `default`, `escape`, `strip`, `money`, `image_url`, `image_tag`, `asset_url`, `stylesheet_tag`, `t`.
- Whitespace control and readable output.
- Scope differences between `render` and legacy `include`.
- Operator evaluation is right-to-left and parentheses are not allowed in Liquid tags.
- Rendering cost: loops, metafield lookups, repeated snippet renders, and large `capture` blocks.

#### Theme architecture

- `layout/theme.liquid`: document shell and repeated regions.
- `templates/*.json`: section composition data, not executable logic.
- `sections/*.liquid`: page modules and section-level schema.
- `sections/*-group.json`: header/footer section groups.
- `blocks/*.liquid`: reusable theme blocks where supported by the architecture.
- `snippets/*.liquid`: reusable Liquid with explicit parameters and scoped variables.
- `assets/`: CSS, JS, images, fonts.
- `config/settings_schema.json` versus `config/settings_data.json`.
- `locales/`: storefront strings and schema translations.
- App blocks and static sections.
- Theme editor events and `shopify_attributes`.
- Section Rendering API where interactivity genuinely requires it.

#### Settings and merchant experience

- Input setting categories and common input types.
- `id`, `label`, `info`, `default`, `visible_if`.
- Section and block settings versus global theme settings.
- Presets: making sections discoverable in the editor.
- `limit` and block constraints.
- Translation keys for schema and customer-facing strings.
- Safe defaults and merchant-friendly labels.
- Settings should not expose performance footguns without explanation.

#### Metafields and metaobjects

- Definitions versus entries.
- Namespaces, keys, types, and ownership.
- Merchant-owned versus app-owned definitions.
- Liquid access: `resource.metafields.namespace.key.value`.
- Metaobject lookup through `metaobjects.type.handle` and iteration limits.
- Reference fields and file references.
- Performance rules: avoid repeated lookups in loops; move invariant lookups outside; limit unpaginated metaobject loops.
- When a theme setting is more appropriate than a metafield.

#### Dawn 16.2.0

- HTML-first, JavaScript-only-when-needed philosophy.
- Section-block architecture (no `blocks/` directory in Dawn 16.2.0).
- Global CSS plus component CSS; no frontend build step.
- Web components/progressive enhancement in `assets/global.js`.
- Localization-first strings.
- Existing reusable snippets such as `card-product`, `price`, and `icon`.
- Section rendering and cart interactions.
- How to extend without editing upstream files unnecessarily.

#### Accessibility and responsiveness

- Semantic landmarks and heading order.
- Link purpose, image alt text, and decorative image handling.
- Keyboard focus visibility and logical tab order.
- No-JavaScript baseline for server-rendered content.
- Color contrast and reduced-motion behavior.
- Responsive images and correct `sizes`.
- Touch-target size and reflow at 320 CSS pixels.
- Testing with keyboard, zoom, and at least one screen reader.

### Suggested session plan

| Session | Focus | Output checkpoint |
| --- | --- | --- |
| 1 | Shopify mental model, Liquid basics, lab 01 | Environment and lab 01 source complete |
| 2 | Theme architecture and settings | Explain layout → template → section → block; settings lab |
| 3 | Snippets, translations, Dawn walkthrough | Refactor lab 01 to production-quality snippet |
| 4 | Metafields/metaobjects | Metaobject-backed product highlight |
| 5 | Dev-store preview and accessibility | Runtime fixes, keyboard and zoom evidence |
| 6 | Second custom section with app blocks | Editor-tested reusable section |
| 7 | Performance foundations | Read LCP/CLS/INP/TTFB definitions; no optimization claims yet |
| 8 | Phase 1 assessment and retrospective | Score ≥80%, remediation list |

### Phase 1 assessment

The assessment has two parts.

**Part A — Explain**

1. What is rendered by `layout/theme.liquid`, and what is inserted by `content_for_header`?
2. Why can a JSON template not contain Liquid logic directly?
3. When should code live in a snippet rather than a section?
4. What is the difference between a section block and a theme block?
5. Why is an empty string truthy in Liquid, and what bug can that cause?
6. Why must `render` parameters be explicit?
7. How does `settings_data.json` differ from `settings_schema.json`?
8. Why can accessing a metafield inside a nested product loop be expensive?
9. What is the performance trade-off of section-specific assets?
10. Why is a clean Theme Check run not proof that a section works?

**Part B — Build**

Build a custom section from a written brief without copying an existing section. Requirements include:

- JSON-template compatibility and a preset;
- at least two setting types and one block type;
- a reusable snippet with LiquidDoc;
- localized customer-facing strings;
- responsive images using Shopify filters;
- accessible markup and keyboard behavior;
- no unnecessary JavaScript;
- no new Theme Check errors or warnings;
- a short implementation note explaining trade-offs and limitations.

Passing score: **80%**. Any critical accessibility or security error requires remediation regardless of score.

## Phase 2 — Shopify Core Web Vitals

**Target: week 3.** Start only when a development store can be measured consistently.

### Phase 2 completion gate

1. Definitions of LCP, CLS, INP, TTFB, FCP, and TBT are explained correctly.
2. Lab data and field data are never conflated.
3. A measurement protocol is followed for every experiment.
4. Each experiment has baseline, controlled change, repeat, result, and interpretation.
5. The storefront is tested on at least one representative mobile profile.
6. At least one third-party/app performance cost is quantified.
7. At least one Liquid/TTFB issue is investigated with evidence.
8. Regressions and inconclusive results are reported honestly.
9. Changes preserve functionality, accessibility, and merchant editability.

### Phase 2 work breakdown

| ID | Task | Status | Deliverable |
| --- | --- | --- | --- |
| P2-01 | Define metric thresholds and lab/field distinction | Not Started | Metric reference with sources |
| P2-02 | Establish baseline pages and measurement protocol | Not Started | Baseline folder per page and device |
| P2-03 | LCP diagnosis and image strategy | Not Started | Experiment report |
| P2-04 | CLS diagnosis, media dimensions, fonts, injected UI | Not Started | Experiment report |
| P2-05 | INP/TBT diagnosis and long-task analysis | Not Started | Trace and interaction log |
| P2-06 | TTFB and Liquid rendering profile | Not Started | Theme Inspector/profile evidence |
| P2-07 | Responsive image and preload strategy | Not Started | Before/after network waterfall |
| P2-08 | CSS delivery and font loading | Not Started | Experiment report |
| P2-09 | JavaScript and third-party/app audit | Not Started | Script inventory and cost table |
| P2-10 | Mobile field-data interpretation with CrUX where available | Not Started | Lab-versus-field comparison |
| P2-11 | Phase 2 benchmark and retrospective | Not Started | Consolidated results and limitations |

### Topics and required evidence

| Topic | Study | Shopify-specific demonstration | Measurement |
| --- | --- | --- | --- |
| LCP | Discovery, priority, download, render | Hero image, product card, app-injected banner | Lighthouse, Performance panel, WebPageTest |
| CLS | Layout instability and font swaps | Missing dimensions, late app banner, font fallback | Layout Shift regions and CLS trace |
| INP | Input delay, processing, presentation | Cart drawer, variant picker, filter drawer | Local interaction traces; TBT only as lab proxy |
| TTFB | Server/Liquid/cache/app work | Collection rendering, metafield loops | Theme Inspector, network timing |
| Images | Format, dimensions, `srcset`, `sizes` | Product and hero media | Network request size and LCP timing |
| JS | Download, parse, execute, long tasks | App embeds, theme scripts | Coverage, Performance trace, Treemap |
| CSS | Blocking, unused rules, recalculation | App-injected CSS, sections | Network and rendering timings |
| Fonts | Discovery, swap, metric mismatch | Shopify font picker, self-hosted font | Font waterfall, CLS |
| Third parties | Tags, pixels, app embeds | Installed app scripts | Request and main-thread cost |
| Preload | Discovery versus priority | `image_tag` `preload`, stylesheet preload | Link headers and waterfall |

## Phase 3 — Shopify Performance Audit

**Target: week 4.** The audit is a reproducible investigation, not a checklist of generic advice.

### Phase 3 completion gate

- Every finding has a problem statement, technical evidence, business impact, performance impact, recommendation, complexity, risk, expected improvement, and actual measured improvement.
- Severity and priority are justified separately.
- Evidence includes exact URL, template, device profile, date, and tool version.
- Findings distinguish theme code, app code, merchant content, platform behavior, and network conditions.
- Recommendations include what not to do and why.
- The report is readable by both a merchant and an engineer.
- A second person could reproduce the measurements.

### Audit categories and tasks

| ID | Category | Status | Required evidence |
| --- | --- | --- | --- |
| P3-01 | Theme architecture and template composition | Not Started | Template/section map, render notes |
| P3-02 | JavaScript and CSS assets | Not Started | Size, coverage, blocking, long tasks |
| P3-03 | Third-party applications | Not Started | App inventory and request ownership |
| P3-04 | App embed scripts | Not Started | Embed-by-embed cost and necessity |
| P3-05 | Render-blocking resources | Not Started | Waterfall and dependency chain |
| P3-06 | Image optimization | Not Started | Oversized images, format, `srcset`, LCP image |
| P3-07 | Font loading | Not Started | Requests, swap behavior, CLS |
| P3-08 | Liquid rendering and TTFB | Not Started | Theme Inspector profile |
| P3-09 | DOM complexity | Not Started | Node counts on key templates |
| P3-10 | Unnecessary network requests | Not Started | Request inventory and redundancy |
| P3-11 | Core Web Vitals | Not Started | Lab and field comparison |
| P3-12 | Mobile performance | Not Started | Throttled mobile evidence |
| P3-13 | Prioritized audit report | Not Started | Ranked findings and roadmap |

### Prioritization model

Use two independent scores:

- **User/business severity:** how much the issue affects visibility, conversion, accessibility, or support cost.
- **Implementation confidence:** expected benefit divided by effort and regression risk.

Priority order: high severity + high confidence → high severity + uncertain benefit → low severity + low effort → defer or reject.

Never use a single opaque "performance score" as the business case.

## Phase 4 — Portfolio and real-world projects

### Project A — Custom Dawn-based storefront

**Status: Not Started**

Requirements:

- at least three custom, reusable sections;
- at least two reusable snippets with LiquidDoc;
- professional settings and presets;
- localized strings;
- responsive behavior at 320 px and up;
- accessible components and keyboard testing;
- optimized images and font strategy;
- no unnecessary JavaScript;
- Theme Check clean for new code;
- architecture note and maintenance guide.

### Project B — Performance optimization case study

**Status: Not Started**

Requirements:

- define a demo storefront and test conditions;
- capture reproducible baseline measurements;
- audit with screenshots, traces, and request tables;
- implement one logical group of fixes at a time;
- repeat measurements under comparable conditions;
- explain regressions and unsuccessful hypotheses;
- report business impact and limitations;
- clearly label demo-store experiments as such;
- never present demo results as client outcomes.

### Portfolio quality gate

- A stranger can run the project from the README.
- No secrets or store credentials are committed.
- Claims link to evidence.
- The before/after includes not just Lighthouse scores but relevant diagnostics.
- The work demonstrates judgment: what was not changed, and why.

## Progress log

### 2026-12-04 — Session 1: foundation

**Completed**

- Inspected the Windows workstation and recorded the toolchain.
- Installed a project-local Shopify CLI 5.2.1 after verifying Node compatibility.
- Allowed only esbuild's pnpm build script.
- Installed the Shopify Liquid VS Code extension 3.12.1.
- Researched current official Shopify Liquid, CLI, theme architecture, settings, metafields, metaobjects, Dawn, and performance documentation.
- Cloned Dawn at v16.2.0, commit `5b0862a`, after the CLI's `--latest` incorrectly selected 15.5.0.
- Ran Theme Check on pristine Dawn: 198 files, 0 errors, 27 warnings; saved JSON evidence.
- Created the project documentation structure and this roadmap.
- Built the first Liquid lab and its exercise/solution notes.
- Ran Theme Check after lab 01 and fixed the one new schema error. Result: 200 files, 0 errors, 27 inherited warnings, and no issues in the two learning files.

**What I learned**

- Current Shopify CLI is Node-based; older Ruby-based CLI 2.x instructions are obsolete.
- Dawn is a reference architecture, not a finished custom brand theme.
- A JSON template is a section manifest; Liquid logic belongs in sections, snippets, or blocks.
- Pristine Dawn has inherited Theme Check warnings, so baseline comparison matters.
- A local checkout needs an exact tag and commit; “latest” tooling output must be verified.
- Section schema names have a 25-character limit; Theme Check caught a 26-character name that looked harmless.
- `section.index` is a template position, not proof that an image is the LCP or above the fold. Eager loading remains a hypothesis until a trace supports it.
- A static pass is necessary but does not validate layout, focus behavior, editor interaction, or image selection.

**Files created or modified**

- `package.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`
- `README.md`
- `docs/environment.md`, `docs/learning-roadmap.md`, `docs/references.md`
- `docs/phase-1/liquid-foundations.md`, `docs/phase-1/theme-architecture.md`
- `docs/phase-1/dawn-architecture.md`
- `docs/phase-1/exercises/01-product-spotlight.md`
- `docs/phase-1/exercises/01-product-spotlight-solution.md`
- `docs/templates/audit-finding.md`
- `docs/templates/performance-experiment.md`
- `docs/measurement-protocol.md`
- `theme/dawn-learning/sections/learning-product-spotlight.liquid`
- `theme/dawn-learning/snippets/learning-product-card.liquid`
- `evidence/baseline/theme-check-pristine-dawn-16.2.0.json`
- `evidence/lab-01/theme-check-lab-01.json`
- `evidence/lab-01/README.md`

**Tests and verification**

- `pnpm install`: pass.
- `shopify version`: 5.2.1.
- `shopify theme check` on pristine Dawn: 0 errors, 27 warnings.
- `shopify theme check` after lab 01: 200 files inspected, 0 errors, 27 warnings. The 27-warning set matches the pristine Dawn baseline; both learning files have 0 issues. Raw JSON saved in `evidence/lab-01/theme-check-lab-01.json`.
- Dev-store preview: not run, blocked on access.

**Remaining limitations**

- No browser rendering or visual evidence yet.
- No Lighthouse, Theme Inspector, or field measurements yet.
- No screen-reader testing yet.
- App-block and theme-editor behavior still need a live preview.
- The first lab is a guided worked example, not an independent assessment.

## Next practical assignment

1. Provide or authorize a Shopify development store for preview. Do not share a password in chat; use the CLI's browser login or a Theme Access token kept outside the repository.
2. Complete the lab 01 reading and answer the five comprehension questions in the exercise file.
3. After the store is connected, add the new section through the theme editor, test at 320 px and desktop widths, keyboard-tab through the cards, and record what breaks.
4. Bring the evidence back before moving to settings, metafields, and the second section.
