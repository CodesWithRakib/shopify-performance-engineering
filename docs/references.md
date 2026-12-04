# Reference index

Accessed: 2026-12-04

This index records the current official sources used for this project. It is intentionally narrow: sources are added when a lesson or experiment relies on them, not as a link dump. Prefer these pages over undated tutorials, especially for Shopify CLI, theme architecture, and performance guidance.

## Research rules

1. Prefer `shopify.dev`, `shopify.com`, `web.dev`, and `developer.chrome.com`.
2. Check whether a page describes current Shopify CLI or legacy CLI 2.x.
3. Record the access date and the specific claim sourced.
4. A vendor recommendation is not a measured result for this storefront.
5. If two sources conflict, identify the version and date; do not silently merge them.
6. Never cite a page for a measurement it does not contain.

## Shopify Liquid

| Source | Use in this project |
| --- | --- |
| [Liquid reference](https://shopify.dev/docs/api/liquid) | Entry point for Shopify's Liquid objects, tags, and filters |
| [Liquid basics](https://shopify.dev/docs/api/liquid/basics) | Syntax, data types, operators, object access, variables |
| [Liquid tags](https://shopify.dev/docs/api/liquid/tags) | Control flow and rendering tags |
| [Liquid filters](https://shopify.dev/docs/api/liquid/filters) | String, array, money, URL, and media filters |
| [Liquid objects](https://shopify.dev/docs/api/liquid/objects) | Storefront data objects and their properties |
| [Product object](https://shopify.dev/docs/api/liquid/objects/product) | Product, variant, availability, and media fields |
| [Collection object](https://shopify.dev/docs/api/liquid/objects/collection) | Product loops and collection data |
| [Metafield object](https://shopify.dev/docs/api/liquid/objects/metafield) | Metafield access, types, lists, and JSON values |
| [Metaobject object](https://shopify.dev/docs/api/liquid/objects/metaobject) | Metaobject access and field values |
| [Snippets](https://shopify.dev/docs/storefronts/themes/architecture/snippets) | `render` parameters, scoping, and LiquidDoc context |
| [LiquidDoc](https://shopify.dev/docs/storefronts/themes/tools/liquid-doc) | Documented snippet parameters and editor validation |

Important facts verified:

- Liquid has six basic data types.
- Only `nil` and `false` are falsy; an empty string is truthy.
- Operators in Liquid tags evaluate right-to-left, and parentheses are not valid grouping syntax.
- Metafield keys named `size`, `first`, or `last` need bracket notation to avoid collision with filters.

## Shopify theme architecture

| Source | Use in this project |
| --- | --- |
| [Theme architecture](https://shopify.dev/docs/storefronts/themes/architecture) | Directory structure and component roles |
| [Templates](https://shopify.dev/docs/storefronts/themes/architecture/templates) | JSON versus Liquid templates |
| [JSON templates](https://shopify.dev/docs/storefronts/themes/architecture/templates/json-templates) | Section composition, wrapper, limits |
| [Sections](https://shopify.dev/docs/storefronts/themes/architecture/sections) | Section files, schema, assets, presets |
| [Blocks](https://shopify.dev/docs/storefronts/themes/architecture/blocks) | Section blocks, theme blocks, app blocks |
| [Section groups](https://shopify.dev/docs/storefronts/themes/architecture/section-groups) | Header/footer groups and group limits |
| [Theme limits](https://shopify.dev/docs/storefronts/themes/architecture/limits) | Templates, sections, blocks, nesting limits |
| [Settings schema](https://shopify.dev/docs/storefronts/themes/architecture/config/settings-schema-json) | Global theme setting definitions and metadata |
| [Settings data](https://shopify.dev/docs/storefronts/themes/architecture/config/settings-data-json) | Saved setting values and presets |
| [Input settings](https://shopify.dev/docs/storefronts/themes/architecture/settings/input-settings) | Setting types and standard attributes |
| [Theme editor integration](https://shopify.dev/docs/storefronts/themes/best-practices/editor/integrate-sections-and-blocks) | Editor selection, reordering, and `shopify_attributes` |
| [Theme store requirements](https://shopify.dev/docs/storefronts/themes/store/requirements) | Required templates, sections, and app-block support |

Important facts verified:

- A JSON template can render up to 25 sections.
- A section can contain up to 50 blocks by default.
- Theme blocks can nest up to 8 levels and a theme has a 300 theme-block-file limit.
- Header and footer sections must use section groups for Theme Store themes.
- A valid theme only strictly requires a layout directory containing `theme.liquid`, though practical themes need more.

## Metafields and metaobjects

| Source | Use in this project |
| --- | --- |
| [About metafields](https://shopify.dev/docs/apps/metafields) | Definitions, namespaces, keys, and ownership |
| [About metaobjects](https://shopify.dev/docs/apps/build/metaobjects) | Definitions, entries, fields, and capabilities |
| [Data modeling with metafields and metaobjects](https://shopify.dev/docs/apps/build/metaobjects/data-modeling-with-metafields-and-metaobjects) | Relationships and typed references |
| [Metaobject limits](https://shopify.dev/docs/apps/build/metaobjects/metaobject-limits) | Liquid per-render limits |
| [Move metafield access outside loops](https://shopify.dev/docs/storefronts/themes/best-practices/performance/move-metafield-access-outside-loops) | Theme-specific access performance guidance |

Important facts verified:

- Metafields are readable in Liquid regardless of Storefront API access settings; Storefront API access applies to headless clients.
- Unpaginated metaobject loops return at most 50 entries per page render.
- Paginated metaobject loops can return up to 250 entries per page.
- Up to 1,000 unique entries of one type can be loaded per page render.
- Only 20 unique handles of one type can be looked up per page render.

## Shopify CLI and tooling

| Source | Use in this project |
| --- | --- |
| [Shopify CLI reference](https://shopify.dev/docs/api/shopify-cli) | Current installation requirements and commands |
| [Shopify CLI for themes](https://shopify.dev/docs/storefronts/themes/tools/cli) | Theme workflow, development themes, authentication |
| [`theme init`](https://shopify.dev/docs/api/shopify-cli/theme/theme-init) | Scaffolding and clone flags |
| [`theme dev`](https://shopify.dev/docs/api/shopify-cli/theme/theme-dev) | Preview, hot reload, and store requirements |
| [`theme check`](https://shopify.dev/docs/api/shopify-cli/theme/theme-check) | Linting flags |
| [Theme Check](https://shopify.dev/docs/storefronts/themes/tools/theme-check) | Purpose and editor integration |
| [Theme Check configuration](https://shopify.dev/docs/storefronts/themes/tools/theme-check/configuration) | Config file, severities, custom checks |
| [Shopify Liquid VS Code extension](https://shopify.dev/docs/storefronts/themes/tools/shopify-liquid-vscode) | Completions, hover docs, formatting, Theme Check |
| [Start building a theme](https://shopify.dev/docs/storefronts/themes/getting-started/create) | Dev-store workflow and first preview |

Important facts verified:

- Current Shopify CLI requires Node.js 22.12 or newer, a package manager, and Git 2.28.0 or newer.
- CLI 5.x is Node-based; Ruby is not a requirement.
- `theme dev` uploads a development theme and requires store access.
- Development themes are deleted after seven days of inactivity.
- The CLI's `theme init --latest` is meant to download the latest release of the clone URL.

Observed in this environment:

- Shopify CLI 5.2.1 with Node 26.8.1 passed local installation, version, and Theme Check commands.
- `theme init ... --clone-url https://github.com/Shopify/dawn.git --latest` selected tag `v15.5.0`, while the current Dawn release was `v16.2.0`. The checkout was corrected manually and verified. Treat tool output as evidence to check, not truth.

## Dawn

| Source | Use in this project |
| --- | --- |
| [Shopify Dawn repository](https://github.com/Shopify/dawn) | Source and design principles |
| [Dawn v16.2.0 release](https://github.com/Shopify/dawn/releases/tag/v16.2.0) | Exact baseline notes |
| [Dawn release notes](https://github.com/Shopify/dawn/blob/v16.2.0/release-notes.md) | Version history in the checked-out source |

Important facts verified:

- Dawn describes itself as HTML-first and JavaScript-only-as-needed.
- Dawn main branch may contain unreleased features; the Theme Store version is stable.
- Themes submitted to the Theme Store must be substantively different from Dawn.
- Dawn 16.2.0 is the baseline used here, at commit `5b0862a30e0f4dd4663d685815b02192263d2efe`.

## Shopify Academy

| Source | Use in this project |
| --- | --- |
| [Liquid Storefronts for Theme Developers path](https://academy.shopify.com/path/liquid-storefronts-for-theme-developers) | Official learning sequence |
| [Getting Started with Liquid for Developers](https://academy.shopify.com/getting-started-with-liquid-for-developers-new) | Liquid fundamentals |
| [Theme Architecture with Liquid for Developers](https://academy.shopify.com/path/liquid-storefronts-for-theme-developers/theme-architecture-with-liquid-for-developers-new) | Layout, templates, sections, settings |
| [Liquid Optimization for Theme Development](https://academy.shopify.com/path/liquid-storefronts-for-theme-developers/liquid-optimization-for-theme-development) | Performance, accessibility, apps |

The free learning path is the primary structured companion. The optional proctored Verified Skills badge is not required to complete this roadmap.

## Performance and Core Web Vitals

Added to the index now because they govern later work; Phase 2 starts only after store access exists.

| Source | Use in this project |
| --- | --- |
| [Shopify performance best practices](https://shopify.dev/docs/storefronts/themes/best-practices/performance) | Theme-specific performance recommendations |
| [Use `image_url` and `image_tag`](https://shopify.dev/docs/storefronts/themes/best-practices/performance/use-shopify-image-filters-efficiently) | Efficient Shopify image rendering |
| [Responsive images with `srcset` and `sizes`](https://shopify.dev/docs/storefronts/themes/best-practices/performance/use-responsive-images) | Image delivery guidance |
| [Use preload hints sparingly](https://shopify.dev/docs/storefronts/themes/best-practices/performance/use-preload-resource-hints-sparingly) | Preload budget and Shopify automatic preloads |
| [Serve assets from the Shopify CDN](https://shopify.dev/docs/storefronts/themes/best-practices/performance/use-shopify-cdn) | Connection overhead and asset hosting |
| [Audit and remove third-party scripts](https://shopify.dev/docs/storefronts/themes/best-practices/performance/audit-remove-third-party-scripts) | App and tag cost |
| [Eliminate font loading delays with system fonts](https://shopify.dev/docs/storefronts/themes/best-practices/performance/use-system-fonts) | Font strategy |
| [Theme Check performance checks](https://shopify.dev/docs/storefronts/themes/best-practices/performance/theme-check-tool) | Static performance checks |
| [web.dev: LCP](https://web.dev/articles/lcp) | Definition and thresholds |
| [web.dev: CLS](https://web.dev/articles/cls) | Definition and thresholds |
| [web.dev: INP](https://web.dev/articles/inp) | Definition and thresholds |
| [web.dev: TTFB](https://web.dev/articles/ttfb) | Definition and thresholds |
| [PageSpeed Insights](https://pagespeed.web.dev/) | Lab and available field data |
| [Chrome Lighthouse](https://developer.chrome.com/docs/lighthouse/overview) | Local lab auditing |
| [WebPageTest](https://www.webpagetest.org/) | Multi-run network and filmstrip evidence |

Important facts verified:

- Shopify already preloads up to 10 render-blocking scripts and stylesheets automatically. Custom preloads share this budget and are sorted after automatic preloads.
- Shopify recommends not lazy-loading an LCP image and using `fetchpriority="high"` where appropriate.
- `sizes="auto"` applies only to lazy-loaded images; eager images need explicit `sizes`.
- Theme Check's `AssetSizeCSS` and `AssetSizeJavaScript` checks are not enabled by default.
- Shopify's font stack can eliminate font requests when system fonts are selected.

## Source maintenance

Review this file at the start of each phase. Mark stale sources, remove legacy guidance, and add new sources only with a specific use. When a source influences a recommendation, cite it in the lesson or experiment rather than relying on this index alone.
