# Dawn 16.2.0 architecture walkthrough

Baseline: tag `v16.2.0`, commit `5b0862a30e0f4dd4663d685815b02192263d2efe`, released 2026-11-16.  
Source: `theme/dawn-learning`.

This document is based on the checked-out source, not on a generic description of Dawn. File counts are from this baseline.

## 1. Why Dawn is the reference

Dawn is Shopify's source-available reference theme. Its stated principles are:

- **Web-native:** use evergreen browser features; progressive enhancement instead of polyfills.
- **Lean and fast:** default functionality to “no” until it earns its cost.
- **Server-rendered:** render business-critical HTML with Liquid on Shopify's servers.
- **Functional, not pixel-perfect:** semantic, accessible markup with resilient design.

Those principles matter more than Dawn's visual design. A custom theme can look completely different and still follow them.

## 2. Baseline inventory

| Folder | Files | Approx. bytes |
| --- | ---: | ---: |
| `layout/` | 2 | 37,651 |
| `templates/` (top level) | 13 (12 JSON, 1 Liquid) | 20,778 |
| `sections/` | 49 (47 Liquid, 2 JSON groups) | 601,587 |
| `snippets/` | 40 | 308,376 |
| `assets/` | 191 | 890,360 |
| `config/` | 2 | 48,929 |
| `locales/` | 92 | 2,677,112 |

There is **no `blocks/` directory** in Dawn 16.2.0 and no theme-local build system (`package.json` is absent). Blocks are defined inside sections. JavaScript and CSS are shipped directly.

This is a deliberately small architecture by modern framework standards. The complexity is in the breadth of features, not a bundler graph.

## 3. The five files to read first

### 3.1 `layout/theme.liquid`

The global document shell. What to notice:

- `<head>` includes canonical, favicon, title, description, meta tags.
- `content_for_header` is required and appears after the initial theme scripts.
- An inline module imports Shopify's Standard Events code from `cdn.shopify.com`.
- Theme scripts are loaded with `defer`.
- Font faces are generated from Shopify font objects with `font_display: 'swap'`.
- A large `{% style %}` block maps theme settings into CSS custom properties.
- `base.css` is global; other component CSS is loaded conditionally.
- The header is rendered with `{% sections 'header-group' %}`.
- `MainContent` is a focus target; a skip link precedes it.
- The footer is rendered with `{% sections 'footer-group' %}`.

The inline style block is large. It is generated from settings so merchant choices affect CSS variables without editing CSS files. For performance, its size and sync cost deserve measurement, not assumptions.

### 3.2 `templates/index.json`

The home page is not a Liquid file. It is a composition of sections:

- `image-banner` with heading and button blocks;
- `featured-collection` with collection settings.

This demonstrates the core rule: **JSON templates compose; sections render**.

### 3.3 `templates/product.json`

The product page is another composition:

- `main-product` with blocks for vendor, title, price, variant picker, quantity, buy buttons, description, share;
- `disclosures`;
- `related-products`.

The product's content is not hardcoded in the template. `main-product.liquid` reads the global `product` object and renders blocks in order. This is why a merchant can reorder price, title, and buy buttons in the editor.

### 3.4 `sections/main-product.liquid`

One of the largest and most important sections. It owns:

- product media gallery placement;
- block rendering and ordering;
- product form context;
- structured data/SEO concerns;
- app-block support;
- sticky product info;
- media and variant behavior;
- styles and script includes.

It supports app blocks (`"type": "@app"`). App blocks are a merchant flexibility feature, but each app block can add runtime cost. Supporting them is not an endorsement of every app.

### 3.5 `snippets/card-product.liquid`

A reusable product card. Key patterns:

- LiquidDoc at the top documents the many parameters.
- `card_product` is passed explicitly.
- It handles placeholder products for the editor.
- It uses conditional CSS classes for theme settings.
- It emits product analytics context for Standard Events.
- It includes responsive image markup and conditional quick-add behavior.

Observed nuance: Dawn 16.2.0 still hand-writes `srcset` for its product card rather than using one `image_tag` call. Shopify's current performance guidance recommends `image_url` + `image_tag` for most new image markup. Do not blindly copy Dawn's legacy image pattern; understand why it exists and compare render cost and output. Our new card uses `image_tag` to practice the current recommended approach.

## 4. CSS architecture

Dawn uses:

- a global `assets/base.css` (about 84 KB in this baseline);
- component CSS files such as `component-card.css`, `component-price.css`, `component-facets.css`;
- section-level inline `<style>` for settings-derived values (padding, color scheme);
- CSS custom properties for design tokens;
- no CSS Modules, CSS-in-JS, Tailwind, or build step.

Loading is conditional:

```liquid
{% if section.settings.image_shape == 'blob' %}
  {{ 'mask-blobs.css' | asset_url | stylesheet_tag }}
{%- endif -%}
```

Consequences:

- A section may load several stylesheets.
- Shared components need their CSS loaded once at the caller level.
- Remote/app CSS is a separate performance and security concern.
- Extra stylesheets increase style recalculation cost and can affect INP.
- Section-scoped `{% stylesheet %}` is available, but it still adds bytes when the section is present.

## 5. JavaScript architecture

Dawn is HTML-first. Most interactions are built with small custom elements in `assets/global.js`:

- `quantity-input`
- `menu-drawer`
- `header-drawer`
- `modal-dialog`
- `deferred-media`
- `slider-component`
- `variant-selects`
- `product-recommendations`
- cart-related components

Scripts are deferred and loaded in `theme.liquid`. There is no React runtime, hydration layer, or client-side router.

Other patterns:

- `details`/`summary` and native form behavior where possible.
- Fetch-based section rendering for cart and recommendations.
- Progressive enhancement: server-rendered content remains readable if JavaScript fails or is delayed.
- Standard Events integration for product and collection view events.

When adding a feature, first ask whether semantic HTML and CSS suffice. If not, write the smallest custom element that supports the interaction and measure INP.

## 6. Settings and design tokens

Dawn's `settings_schema.json` uses `color_scheme_group` and `color_scheme` settings. This is supported legacy architecture; Shopify's current reference says new themes should use `color_palette`. Do not “modernize” Dawn's color system in this learning project without a specific exercise and migration plan.

The layout converts merchant settings to CSS variables, for example:

```css
--color-background: {{ scheme.settings.background.red }}, ...;
--page-width: {{ settings.page_width | divided_by: 10 }}rem;
--font-body-family: {{ settings.type_body_font.family }}, {{ settings.type_body_font.fallback_families }};
```

This is a useful pattern to learn:

- settings are data;
- Liquid translates data into initial CSS;
- browser CSS applies design consistently;
- JavaScript is not needed to set theme tokens.

## 7. Localization

Dawn has extensive locale files. Customer-facing strings are referenced by keys:

```liquid
{{ 'products.product.sold_out' | t }}
```

Schema labels use `t:` keys. This is not optional polish for a production theme; it determines whether merchants can translate the theme and whether the theme passes marketplace expectations.

When creating a custom section, decide early whether it is:

- a private learning section with English merchant content and existing product keys; or
- a production section with its own schema and storefront translations.

Adding English defaults for merchant content is acceptable in a lab. Hardcoding customer-facing interface labels such as “Sold out” is not.

## 8. Standard Events and product analytics

Dawn 16.2.0 imports Shopify's Standard Events module and wraps product/collection elements such as:

```liquid
<product-component view-event-payload="...">
  ...
</product-component>
```

This supports cart and analytics interoperability without loading a heavy analytics framework. When customizing product cards, do not accidentally strip the event wrapper unless you have checked the analytics impact. Our learning card deliberately does not add analytics events yet; that is a Phase 1 follow-up after the basic architecture is understood.

## 9. Inherited Theme Check warnings

Pristine Dawn 16.2.0 reports:

- 198 files inspected;
- 0 errors;
- 27 warnings;
- 0 informational findings.

Warning categories include unused documentation parameters, naming style, unused assignments, Liquid complexity, and an unknown `scheme_classes` self-reference that Theme Check treats as undefined.

The baseline is saved at `evidence/baseline/theme-check-pristine-dawn-16.2.0.json`.

Rules for this project:

1. Do not fix upstream warnings inside a feature commit.
2. New custom files must add no issues.
3. If a custom file triggers a warning, fix it or document why a local suppression is justified.
4. Keep a before/after count to catch accidental regressions.

## 10. Extension strategy

Use this decision order:

1. **Theme editor setting** if the merchant should control content or presentation.
2. **New section** if it is a page-level module.
3. **Section block** if content belongs to that section and is reorderable.
4. **Snippet** if markup is reused or extraction improves maintainability.
5. **New CSS/JS asset** only when the feature needs it.
6. **Edit a Dawn core file** only for a genuinely global behavior change, with a documented merge risk.

For this project:

- custom source lives in new `learning-*` sections and snippets;
- core edits are avoided unless the lesson requires them;
- each core edit, if unavoidable, gets a diff note in the phase documentation.

## 11. What Dawn does not teach you

Dawn is a reference, not a complete professional services playbook. It does not automatically teach:

- app-cost attribution;
- third-party script governance;
- field-data analysis;
- merchant-specific content governance;
- accessibility testing with assistive technology;
- large-catalog performance patterns;
- multi-market behavior;
- theme update conflict resolution.

Those are later phases and real project skills.

## 12. Dawn update policy for this project

The repository is a vendored snapshot, not a Git submodule. The exact upstream tag and commit are recorded.

To evaluate a future Dawn release safely:

1. Clone the new tag into a separate folder.
2. Diff it against the current baseline.
3. Read release notes.
4. Run Theme Check on both.
5. Apply custom changes to an unpublished copy.
6. Test functionality and performance.
7. Only then decide whether to migrate.

Never run a blind `git pull` over a customized theme and call it an update.

## 13. Reading exercises

1. Where does the product page enter `main-product.liquid`?
2. Which parts of the product page are blocks, and why?
3. Which CSS files does the featured collection load?
4. How does Dawn make the header available to every page without putting header markup in each template?
5. Find a custom element and describe its no-JS fallback.
6. Why is `card-product.liquid` a snippet rather than a section?
7. What would be the risk of editing `layout/theme.liquid` to add a third-party tag?
8. Why is a clean Theme Check result not evidence that the theme is fast?

## 14. Sources

- [Dawn repository](https://github.com/Shopify/dawn)
- [Dawn v16.2.0 release](https://github.com/Shopify/dawn/releases/tag/v16.2.0)
- [Theme architecture](https://shopify.dev/docs/storefronts/themes/architecture)
- [Sections](https://shopify.dev/docs/storefronts/themes/architecture/sections)
- [Snippets](https://shopify.dev/docs/storefronts/themes/architecture/snippets)
- [Shopify performance best practices](https://shopify.dev/docs/storefronts/themes/best-practices/performance)
