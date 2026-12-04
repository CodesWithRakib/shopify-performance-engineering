# Shopify theme architecture

Purpose: understand how a Shopify storefront becomes HTML, where to put a feature, and which files are safe to customize.

## 1. Request path

A simplified storefront request:

```text
Request for /collections/shoes
        │
        ▼
layout/theme.liquid
  ├── <head>, global CSS/JS, content_for_header
  ├── header section group
  ├── {{ content_for_layout }}
  │       │
  │       ▼
  │   templates/collection.json
  │       ├── section: main-collection-banner
  │       ├── section: main-collection-product-grid
  │       │       ├── block: filters
  │       │       ├── block: product-card
  │       │       └── snippets/card-product.liquid
  │       └── section: related-collections
  └── footer section group
```

Liquid runs on Shopify's servers. The browser receives HTML, CSS, and JavaScript. There is no client-side React tree to hydrate unless the theme deliberately adds one.

## 2. Directory map

A theme uses this standard structure:

```text
theme/
├── assets/       CSS, JS, images, fonts, static downloadable files
├── blocks/       optional theme block Liquid files (reusable across sections)
├── config/       settings_schema.json, settings_data.json, markets.json
├── layout/       theme.liquid plus alternate layouts; theme.liquid is required
├── locales/      storefront and schema translations
├── sections/     sections and section groups (*-group.json)
├── snippets/     reusable Liquid with no merchant-facing settings
└── templates/    JSON or Liquid page templates, including customer templates
```

These folder names are fixed. Arbitrary subdirectories are not supported in the theme package. Dawn 16.2.0 uses section blocks and therefore has no `blocks/` directory.

## 3. Layout: the document shell

`layout/theme.liquid` is the base for normal pages. It typically contains:

- `<!doctype html>`, `<html>`, `<head>`, viewport, canonical, title, meta description;
- favicon and social meta tags;
- font declarations;
- global CSS and JS;
- `{{ content_for_header }}` — required Shopify-injected head content, apps, analytics, and platform scripts;
- header section group;
- `{{ content_for_layout }}` — the page template output;
- footer section group;
- `{{ content_for_footer }}` where the theme uses it.

`templates/` files supply the inside of `content_for_layout`. A theme file can request a different layout:

```json
{
  "layout": "full-width",
  "sections": {},
  "order": []
}
```

Layouts are not components. Avoid moving page-specific markup into the layout; it will load on every page.

## 4. Templates: composition versus logic

### JSON templates

Modern page templates are usually JSON:

```json
{
  "sections": {
    "banner": {
      "type": "image-banner",
      "blocks": {
        "heading": {
          "type": "heading",
          "settings": {
            "heading": "New season"
          }
        }
      },
      "block_order": ["heading"],
      "settings": {
        "image_height": "medium"
      }
    }
  },
  "order": ["banner"]
}
```

JSON templates:

- list sections and saved settings;
- let merchants add, remove, and reorder sections;
- cannot contain Liquid code;
- can render up to 25 sections;
- should reference sections that contain the actual Liquid logic.

If a template needs dynamic logic, put it in a section, block, or snippet — not in JSON.

### Liquid templates

A `.liquid` template can contain markup directly, but it gives up the JSON template's section composition model. They are mainly used where required, such as gift card templates, or for legacy structures. Do not mix both formats for the same template name.

### Alternate templates

A product can use `product.alternate.json`; Dawn or the merchant assigns the template to a product. This is a common way to create a campaign-specific product layout without changing the product object.

## 5. Sections

A section is a reusable, merchant-customizable module rendered by a template or section group.

```liquid
<section class="learning-feature page-width" aria-labelledby="LearningFeature-{{ section.id }}">
  <h2 id="LearningFeature-{{ section.id }}">
    {{ section.settings.heading | escape }}
  </h2>

  {% for block in section.blocks %}
    <div {{ block.shopify_attributes }}>
      {{ block.settings.text | escape }}
    </div>
  {% endfor %}
</section>

{% schema %}
{
  "name": "Learning feature",
  "settings": [
    {
      "type": "text",
      "id": "heading",
      "label": "Heading",
      "default": "Featured"
    }
  ],
  "blocks": [
    {
      "type": "text",
      "name": "Text",
      "settings": [
        {
          "type": "text",
          "id": "text",
          "label": "Text"
        }
      ]
    }
  ],
  "presets": [
    {
      "name": "Learning feature"
    }
  ]
}
{% endschema %}
```

Key section concepts:

| Concept | Meaning |
| --- | --- |
| `{% schema %}` | Section metadata, settings, blocks, presets, availability |
| `section.id` | Unique instance ID; use it to scope CSS and DOM IDs |
| `section.settings` | Merchant values for this section instance |
| `section.blocks` | Ordered block objects |
| `block.shopify_attributes` | Adds editor attributes so the block can be selected/reordered |
| `presets` | Makes the section insertable via the theme editor |
| `limit` | Restricts total blocks |
| `max_blocks` | Restricts merchant-editable blocks |
| `enabled_on` / `disabled_on` | Limits templates where the section can be used |
| `{% stylesheet %}` / `{% javascript %}` | Section-scoped assets |

### Section naming convention

Dawn generally uses names such as:

- `main-product.liquid` for the primary product template section;
- `featured-collection.liquid` for a merchant-addable marketing section;
- `header.liquid` for the header section;
- `header-group.json` and `footer-group.json` for section groups.

Follow this clarity rather than inventing abbreviations.

### Static versus dynamic sections

A dynamically added section is included through a JSON template or section group and appears in the editor. A statically rendered section uses `{% section 'name' %}`. Static sections have limited editor behavior and cannot accept app blocks. Prefer dynamic JSON sections for merchant-customizable page content.

## 6. Blocks

### Section blocks

Defined inside one section's schema. They can be added, removed, and reordered only in that section. They are the right tool when the block only makes sense with that section.

### Theme blocks

Theme blocks live in `blocks/*.liquid` and can be reused across sections and nested. They are powerful but add architectural and editor complexity. Dawn 16.2.0 predates this pattern in its main structure and uses section blocks.

### App blocks

Apps can provide blocks of type `@app` for sections that opt in:

```json
"blocks": [
  { "type": "@app" }
]
```

The section then renders each app block, usually with `{% render block %}`. App blocks are important for merchant flexibility, but each one can add JavaScript, CSS, network requests, and DOM. Supporting an app block does not mean the app is free.

App blocks are not supported in statically rendered sections.

### Block limits

Defaults:

- 50 blocks per section (can be reduced);
- 25 sections per JSON template;
- 1,250 blocks per JSON template or section group;
- 8 levels of theme block nesting;
- 300 theme block files per theme.

## 7. Section groups

Header and footer are composed with section groups:

```json
{
  "type": "header",
  "name": "Header group",
  "sections": {
    "header": {
      "type": "header",
      "settings": {}
    }
  },
  "order": ["header"]
}
```

`layout/theme.liquid` renders the group with `{% sections 'header-group' %}`. Theme Store requirements expect header and footer sections to use section groups.

## 8. Snippets

A snippet is reusable Liquid with no merchant-facing settings and no appearance in the editor. Use it for:

- a product card;
- price markup;
- an icon;
- a media element;
- repeated structural markup;
- a complex fragment extracted from a section for readability.

```liquid
{% render 'learning-product-card',
  product: product,
  badge: block.settings.badge,
  loading: 'lazy'
%}
```

Snippet rules:

- `render` isolates scope; pass dependencies explicitly;
- use LiquidDoc to document inputs;
- avoid rendering the same heavy snippet many times unnecessarily;
- a snippet that loads a stylesheet can create duplicate `<link>` tags if called in a loop — load shared CSS once at the section or layout level.

### Snippet versus section

| Question | Snippet | Section |
| --- | --- | --- |
| Merchant configures it in the editor? | No | Yes |
| Can be inserted as a page module? | No | Yes |
| Reusable in arbitrary contexts? | Yes, by explicit render | Within templates/groups |
| Has schema and blocks? | No | Yes |
| Should contain page-level structure? | Usually no | Yes |

## 9. Settings and data

### Global settings

`config/settings_schema.json` defines categories and setting definitions shown in Theme settings. `config/settings_data.json` stores the current merchant values and presets. Access values through `settings`.

```json
{
  "type": "color",
  "id": "brand_accent",
  "label": "Accent color",
  "default": "#1A1A1A"
}
```

```liquid
{{ settings.brand_accent }}
```

Do not hand-edit `settings_data.json` to add a setting. Add it to the schema; the editor writes the data.

### Section and block settings

Defined in section schema, accessed through `section.settings` and `block.settings`. Prefer them when the value changes per section or section instance.

### Content versus presentation

- Content: headings, body text, images, product selections, links.
- Presentation: color scheme, spacing, image ratio, layout.
- Keep them separate where possible. A merchant should not have to enter a CSS class to change spacing.
- Use presets to give sections sensible starting content/layout.

### Limits of settings

Do not use a theme setting for data that changes per product, customer, market, or order. That belongs in metafields, metaobjects, or platform features. Theme settings are global to the theme and edited by merchants.

## 10. Localization

Customer-facing strings should be translated, not hard-coded:

```liquid
{{ 'products.product.sold_out' | t }}
```

Schema labels can use translation keys such as `t:sections.my_section.name`. Locale files live in `locales/`. Dawn uses:

- `en.default.json` for storefront strings;
- `en.default.schema.json` for theme editor/schema strings.

Adding a new section should include its strings in these files when the section is intended for a production theme. For the first lab, existing product/price keys are reused and the custom merchant content is entered through settings.

## 11. Assets and rendering

### CSS

Dawn ships a global `base.css` and component-level CSS files. CSS can be referenced with:

```liquid
{{ 'component-card.css' | asset_url | stylesheet_tag }}
```

Consider:

- every stylesheet is a network request and can affect rendering;
- `stylesheet_tag` can preload, but preload is not free and shares Shopify's budget;
- section-scoped `{% stylesheet %}` avoids loading a section's styles when the section is absent, but can still add weight when present;
- do not load large CSS solely to style a small section.

### JavaScript

Dawn uses deferred global scripts and small custom elements. The default is HTML-first. Before adding JavaScript, ask whether CSS, native HTML elements, or server-rendered markup can do the job.

If JavaScript is necessary:

- use `defer` unless there is a measured reason not to;
- prefer modules and small custom elements;
- do not add a framework for interactions that native HTML can handle;
- test a no-JavaScript baseline;
- measure INP for the interaction you add.

### Images

Use `image_url` and `image_tag`, not hand-built CDN paths. Define meaningful `sizes`; do not request desktop images on mobile.

## 12. Theme editor behavior

Merchants edit sections and blocks in the Shopify theme editor. For blocks to be selectable, add:

```liquid
<div class="card" {{ block.shopify_attributes }}>
```

Use `section.id` for CSS class names and unique DOM IDs:

```liquid
{% assign heading_id = 'SectionHeading-' | append: section.id %}
```

Do not rely on `block.id` alone for accessibility relationships without checking uniqueness and stability. The theme editor can duplicate and reorder sections, so IDs must be instance-scoped.

Sections need a `preset` to appear in the editor's Add section menu. Sections without presets must be added manually to JSON and cannot be removed through the editor.

## 13. Theme limits worth knowing

| Limit | Value |
| --- | --- |
| JSON templates per theme | 1,000 |
| Sections per JSON template | 25 |
| Section groups per theme | 20 |
| Sections per section group | 25 |
| Blocks per section | 50 default |
| Blocks per JSON template/group | 1,250 |
| Theme block nesting depth | 8 |
| Theme block files | 300 |
| Themes per store | Plan-dependent |

These limits matter when designing reusable systems, not just individual pages.

## 14. Architecture decisions

### Extend new files first

Prefer:

- new custom sections;
- new snippets;
- new assets;
- locale additions.

Avoid editing Dawn's core files unless the change is genuinely global. Every core edit increases future merge risk. Keep a list of core edits in the project documentation.

### Content should survive updates

Dawn updates do not preserve edits to theme files. Settings and content may carry over, but code modifications require a merge strategy. Keep custom work isolated and test updates on an unpublished copy.

### Server-render first

If content can be rendered in Liquid, render it there. Do not fetch product data or marketing copy with client-side JavaScript just to use a framework you know. The browser should receive the content it needs to render.

## 15. Exercises before moving on

1. Draw the render path for the Dawn home page from `theme.liquid` through `templates/index.json`.
2. Identify which Dawn file controls the header and which controls the product page's primary content.
3. Explain why adding a Liquid `{% for %}` loop to a JSON template fails.
4. Determine where the final price markup comes from in Dawn.
5. Find one place where Dawn uses a section block instead of a separate snippet, and explain why.
6. Find one place where a snippet is the better boundary.

## 16. Source reading

- [Theme architecture](https://shopify.dev/docs/storefronts/themes/architecture)
- [JSON templates](https://shopify.dev/docs/storefronts/themes/architecture/templates/json-templates)
- [Sections](https://shopify.dev/docs/storefronts/themes/architecture/sections)
- [Blocks](https://shopify.dev/docs/storefronts/themes/architecture/blocks)
- [Section groups](https://shopify.dev/docs/storefronts/themes/architecture/section-groups)
- [Snippets](https://shopify.dev/docs/storefronts/themes/architecture/snippets)
- [Input settings](https://shopify.dev/docs/storefronts/themes/architecture/settings/input-settings)
- [Theme limits](https://shopify.dev/docs/storefronts/themes/architecture/limits)
