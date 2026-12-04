# Lab 01 solution — Product spotlight

Status: worked reference; runtime review still blocked on store access  
Date: 2026-12-04  
Canonical source:

- `theme/dawn-learning/sections/learning-product-spotlight.liquid`
- `theme/dawn-learning/snippets/learning-product-card.liquid`

This is a worked example, not an independent assessment. The useful part is the reasoning and the limitations, not the fact that the files exist.

## What the solution demonstrates

| Concept | Decision in the lab |
| --- | --- |
| Section boundary | One merchant-configurable page module in `sections/` |
| Reuse boundary | One card renderer in `snippets/` with an explicit contract |
| Editor model | Section settings plus up to three product blocks |
| Rendering model | Server-rendered Liquid and HTML; zero JavaScript |
| Image model | Shopify CDN transformations, `srcset`, `sizes`, a reserved media box |
| Styling model | Dynamic spacing in `{% style %}`; component CSS in `{% stylesheet %}` |
| Accessibility | Semantic list, heading relationship, text price labels, visible focus, reduced motion |
| Safety model | Blank products are skipped; the empty instruction appears only in design mode |
| Quality gate | No new Theme Check offenses compared with the pristine Dawn baseline |

## 1. Data model before markup

The section owns the collection-level presentation. The block owns one chosen product and its badge. The snippet owns one card and knows nothing about sections, blocks, or editor state.

| Value | Owner | Why |
| --- | --- | --- |
| Heading, introduction | Section settings | One set of copy for the whole module |
| Color scheme, padding | Section settings | Presentation choices that can vary per instance |
| Product selection | Block setting | Reorderable and removable by the merchant |
| Badge | Block setting | Belongs to one product in this section, not to the product globally |
| Image loading strategy | Section caller | Depends on placement, which the snippet cannot know |
| Product title, price, availability | Product object | Store data, not duplicated settings |
| Card markup and internal CSS classes | Snippet | Reusable rendering boundary |

This separation matters. If "badge" were a section setting, two products could not have different badges. If image loading were decided inside the snippet, every reuse would inherit a page-level assumption.

## 2. Render path

The output path is:

```text
JSON template
  -> section type learning-product-spotlight
    -> section settings and section.blocks
      -> render 'learning-product-card' with explicit parameters
        -> product, image, price, availability, badge
```

Inside the section:

1. Compute a unique heading ID from `section.id`.
2. Scan blocks once to determine whether any real product was selected.
3. Emit spacing CSS scoped by `section.id`.
4. Emit the color-scheme wrapper.
5. Emit the header only when there is content.
6. Emit the product list only when at least one block has a product.
7. Render each valid block through the card snippet.
8. In design mode only, explain how to populate an empty section.

The section does not query a collection. The merchant deliberately chooses up to three products, so the data set is bounded and explicitly curated.

## 3. Snippet contract

The snippet starts with LiquidDoc:

```liquid
{% doc %}
  @param {product} product - The product to render. Required.
  @param {string} [badge] - Optional short badge label.
  @param {string} [loading] - Image loading strategy: eager or lazy. Defaults to lazy.
{% enddoc %}
```

The caller supplies all three values:

```liquid
{% render 'learning-product-card',
  product: block_product,
  badge: block.settings.badge,
  loading: image_loading
%}
```

`render` gives the snippet an isolated scope. It does not inherit variables assigned in the section. Passing data explicitly has three benefits:

- the snippet cannot silently depend on a caller's local variable names;
- another section can reuse it with a different loading policy or badge source;
- the contract can be documented and checked.

Platform globals such as `routes`, `settings`, and translation filters still exist. "Explicit" means explicit about context-dependent data, not pretending Liquid has no global objects.

## 4. Key implementation decisions

### 4.1 Blank products and empty state

The section pre-scans blocks:

```liquid
{%- liquid
  assign has_products = false
  for block in section.blocks
    if block.settings.product != blank
      assign has_products = true
      break
    endif
  endfor
-%}
```

Then it renders the `<ul>` only when `has_products` is true. This avoids a public page containing an empty list and a merchant seeing a blank module with no explanation. The fallback paragraph is guarded by `request.design_mode`, so storefront customers never see developer instructions.

`!= blank` is used instead of a bare truthiness test. Liquid treats an empty string as truthy, so a blank text setting can enter a branch that was meant to require content. A product drop is a different object type, but the same defensive habit applies throughout the theme.

### 4.2 Escaping and trusted rich text

The heading is plain text, so it is escaped:

```liquid
{{ section.settings.heading | escape }}
```

The introduction is a `richtext` setting and is rendered as HTML:

```liquid
<div class="learning-spotlight__intro rte">
  {{ section.settings.intro }}
</div>
```

The schema type matters. Shopify sanitizes rich-text setting output, and escaping it would show literal `<p>` tags. Plain text must be escaped; rich text is intentionally HTML. Do not copy the raw-output pattern to a `text` or `textarea` setting.

### 4.3 Responsive images

The snippet uses one filter chain:

```liquid
{{
  card_image
  | image_url: width: 720
  | image_tag:
    widths: '240, 360, 480, 720',
    sizes: '(min-width: 990px) 30vw, (min-width: 600px) 45vw, 92vw',
    loading: card_loading,
    class: 'learning-product-card__image',
    alt: image_alt
}}
```

Each part has a separate job:

- `image_url` asks Shopify's image service for a transformed source instead of constructing a CDN path.
- `image_tag` produces the `<img>` markup and the candidate set.
- `widths` defines the available candidate widths; the browser chooses rather than downloading all of them.
- `sizes` describes the expected layout width at each breakpoint. If it lies, the browser chooses a poor candidate.
- `aspect-ratio: 4 / 5` on the media wrapper reserves vertical space before the image arrives.
- `object-fit: cover` prevents distortion inside that reserved box.

The layout still needs browser verification: the selected candidate, transferred bytes, whether the image is the LCP element, and whether the real card width matches the `sizes` estimate cannot be proven by Theme Check.

### 4.4 Entire-card link with a visible focus state

The title link receives a pseudo-element that covers the card:

```css
.learning-product-card__title-link::after {
  position: absolute;
  inset: 0;
  content: "";
}
```

The card is `position: relative`, so the overlay is contained. The link remains the only interactive element, which avoids nested links and duplicate tab stops. Focus is moved to the card outline with `:focus-within`, while the link's own outline is suppressed. This is the pattern to test with keyboard and forced-colors mode; a static read is not enough.

### 4.5 No JavaScript

There is no carousel, drawer, quick-add, or hover-only content. Grid, focus, and hover presentation are CSS. The section remains complete with JavaScript disabled. Reduced-motion users get no image transform:

```css
@media (prefers-reduced-motion: reduce) {
  .learning-product-card__image {
    transition: none;
  }

  .learning-product-card:hover .learning-product-card__image {
    transform: none;
  }
}
```

### 4.6 Editor integration

Each block wrapper contains:

```liquid
{{ block.shopify_attributes }}
```

This gives the editor the attributes needed to select and reorder the block. The section has a preset, so it is discoverable in the Add section menu. The schema name is `"Learning spotlight"` rather than `"Learning product spotlight"` because Theme Check enforces a 25-character maximum for section names; the longer name produced a `ValidSchemaName` error on the first run.

## 5. Static verification

Command:

```powershell
pnpm theme:check
```

Recorded result after the schema-name fix:

| Measurement | Pristine Dawn 16.2.0 | Lab 01 |
| --- | ---: | ---: |
| Files inspected | 198 | 200 |
| Errors | 0 | 0 |
| Warnings | 27 | 27 |
| Issues in new learning files | n/a | 0 |

The 27 warnings are the inherited Dawn baseline, not new lab defects. The comparison found no added issue. Raw JSON is stored at `evidence/lab-01/theme-check-lab-01.json`; the pristine baseline is at `evidence/baseline/theme-check-pristine-dawn-16.2.0.json`.

`valid: true` here means the default Theme Check fail level passed. It does **not** mean the theme is warning-free, accessible, visually correct, or fast. Static analysis cannot render the section, select a responsive image candidate, calculate layout shift, or measure Liquid render time.

## 6. Answers to the five lab questions

### 1. Why pre-scan for products?

Without `has_products`, the section would render a `<ul>` even when every block is empty or no blocks exist. On the storefront that is an empty module and an empty list in the accessibility tree. In the editor, the merchant sees blank space with no clue that a product must be chosen. The design-mode message gives that clue without leaking into the customer experience.

`block.settings.product != blank` is safer than a bare truthiness check because Liquid's truthiness rules are surprising: empty strings are truthy. `blank` expresses the actual requirement — a usable product selection — and keeps the intent clear if the setting type changes later.

### 2. Why pass parameters explicitly to `render`?

`render` isolates the snippet from the caller's local scope. A variable assigned in the section is not available inside the snippet unless it is passed or is a platform global. Explicit parameters create a documented data contract, prevent accidental coupling, and let another section reuse the card with a different badge or loading policy. LiquidDoc makes that contract visible to developers and editor tooling.

### 3. Why escape the heading but not the introduction?

The heading has schema type `text`, so its value is plain text. Escaping prevents characters from becoming markup and protects the document structure. The introduction has schema type `richtext`; Shopify sanitizes that HTML, and the theme intends to render paragraphs and inline formatting. Escaping it would display the tags instead of applying them. The rule is "match the output encoding to the trusted input type," not "escape everything" or "trust everything."

### 4. What does each image decision solve?

- `image_url` creates a Shopify CDN image URL at a requested width.
- `image_tag` emits the image element and its responsive candidate metadata.
- `widths` defines candidate sizes so mobile does not have to download a desktop asset.
- `sizes` tells the browser how wide the image will render at each breakpoint.
- `aspect-ratio` reserves the media box before load, reducing layout-shift risk.
- `object-fit` preserves the intended crop without distortion.

Only a browser can confirm the chosen candidate, actual bytes, LCP identity and timing, CLS contribution, and whether the rendered width matches the `sizes` estimate.

### 5. Why is `section.index <= 2` only a heuristic?

`section.index` describes the section's position in the template, not the viewport, the LCP element, or the user's connection. A section second in the template can still be below the fold on mobile. Eager-loading up to three product images can consume bandwidth that the real hero image needs, delay another critical request, and download bytes the user never sees. It also does not set `fetchpriority="high"`, so it is not a complete LCP priority strategy.

Phase 2 must identify the LCP element and LCP resource in a trace, inspect the selected image candidate and network priority, and compare repeated baseline and variant runs under the same conditions. Only then can the loading change be described as an optimization rather than a guess. Field data is separate again: a lab improvement does not prove an improvement in CrUX.

## 7. Answers to the Liquid foundations comprehension checks

These are the seven questions at the end of [Liquid foundations](../liquid-foundations.md).

1. **Empty badge and truthiness.** `{% if section.settings.badge %}` treats `""` as truthy, so an empty badge can render an empty element and enter a branch meant for real content. Use `!= blank` or compare with `empty`.
2. **Section variable disappears in a snippet.** `render` creates an isolated scope. Parent-assigned variables are not inherited; pass them as named parameters.
3. **JSON template versus section.** A JSON template is composition data: which sections exist, their settings, blocks, and order. A section is executable Liquid plus markup, schema, and optional scoped assets. JSON cannot contain Liquid control flow.
4. **Pass a value or read a global?** Pass context-dependent data that the snippet needs to render correctly. Read genuine platform globals when they are part of the storefront contract. Prefer an explicit parameter when in doubt because it documents the dependency.
5. **Why use `image_tag`?** It centralizes Shopify's CDN transformation and responsive markup, reducing hand-written errors and avoiding one filter call per candidate. It can reduce transferred bytes by allowing the browser to choose a smaller candidate, but "faster" is a measurement claim, not a property of the tag itself.
6. **Metafield lookup outside a loop is a TTFB concern.** Liquid runs on Shopify's servers before the response. Repeated lookups inside a loop can add server-side work and increase time to first byte. They are not browser JavaScript execution.
7. **What Liquid should never do.** It should not implement authentication, authorization, payment logic, secret handling, or complex client-side interaction. It is a server-side templating language, not a security boundary or application runtime.

## 8. Trade-offs and limitations

- **No preview.** The section has not been added to a JSON template or seen in a browser. Layout, focus clipping, forced-colors behavior, image choice, and editor behavior remain unverified.
- **No accessibility test.** Semantic choices are deliberate, but keyboard, zoom, screen reader, contrast, and 320 px reflow still need evidence.
- **Eager loading is provisional.** The `section.index` heuristic may be wrong. It is documented as provisional because no LCP trace exists.
- **No `fetchpriority`.** The lab does not guess at LCP priority. Adding it without identifying the LCP element could prioritize the wrong resource.
- **Merchant strings are not fully localized.** Existing storefront product/price strings use Dawn's locale keys, but the new schema labels and editor-only empty message are English. Localization is a later Phase 1 task; do not call this production-localized.
- **Image alt fallback is a compromise.** The code uses the image's alt text, then the product title. That is reasonable for a product card but should be reviewed with real catalog content; a title is not always a description of the image.
- **One card composition only.** No quick-add, variant selection, rating, or metafield badge. Those add interaction, data, and performance questions that belong in later labs.
- **CSS placement.** Section-scoped CSS is convenient, but its delivery and weight have not been measured. Do not infer performance from the tag used.
- **Editor behavior is inferred from the API contract.** `shopify_attributes` and a preset are present, but selection, reordering, and section insertion have not been tested live.
- **Theme Check is not a runtime test.** The passing result covers static rules only.

## 9. Review questions for the next session

1. At 320 px, does the card title remain readable without horizontal scrolling?
2. Does the focus ring appear around the whole card and remain visible against every color scheme?
3. Does the overlay link accidentally cover content the merchant needs to select in the editor?
4. Which image candidate does the browser actually choose at 390 px and at 1440 px?
5. Is the first card image the LCP element? If not, what is?
6. Does eager loading in the second section delay the real LCP resource on a throttled mobile profile?
7. What happens when a product has no image, is sold out, or has a compare-at price lower than the price?
8. Does the section survive translation and right-to-left layout without hard-coded assumptions?

## Sources

- [Sections](https://shopify.dev/docs/storefronts/themes/architecture/sections)
- [Blocks](https://shopify.dev/docs/storefronts/themes/architecture/blocks)
- [Snippets](https://shopify.dev/docs/storefronts/themes/architecture/snippets)
- [LiquidDoc](https://shopify.dev/docs/storefronts/themes/tools/liquid-doc)
- [Responsive images](https://shopify.dev/docs/storefronts/themes/best-practices/performance/use-responsive-images)
- [Shopify image filters](https://shopify.dev/docs/storefronts/themes/best-practices/performance/use-shopify-image-filters-efficiently)
- [Theme editor integration](https://shopify.dev/docs/storefronts/themes/best-practices/editor/integrate-sections-and-blocks)
- [Theme Check](https://shopify.dev/docs/storefronts/themes/tools/theme-check)
