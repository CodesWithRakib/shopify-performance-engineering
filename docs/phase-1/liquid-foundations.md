# Liquid foundations for a frontend developer

Purpose: build the correct mental model before writing theme code. This is not a generic JavaScript tutorial. It focuses on where Shopify differs from React/Next.js and where those differences cause bugs or performance problems.

## 1. The one-sentence model

Liquid is a server-side template language that Shopify renders into HTML before the browser receives the page; it has no client-side state, event handlers, imports, or hydration.

If you remember one thing: **Liquid decides what HTML exists; JavaScript decides what happens after it exists.**

## 2. Output versus logic

```liquid
{{ product.title }}                {%- comment -%} output {%- endcomment -%}
{% if product.available %}...{% endif %}  {%- comment -%} logic {%- endcomment -%}
```

- `{{ ... }}` outputs a value.
- `{% ... %}` executes a tag such as `if`, `for`, `assign`, `render`, or `schema`.
- Liquid comments: `{% comment %} ... {% endcomment %}` or inline `{% # ... %}`.
- Whitespace-control dashes trim adjacent whitespace: `{%- if ... -%}`.

Whitespace control changes HTML source, not just editor appearance. It can affect inline text spacing and preformatted content.

## 3. Data types

Liquid has six basic output types:

| Type | Example | Notes |
| --- | --- | --- |
| String | `"New"` | No template interpolation inside quotes |
| Number | `12`, `2.5` | Numeric filters often return strings or integers |
| Boolean | `true`, `false` | Only `false` and `nil` are falsy |
| Nil | `nil` | Missing value; output is blank |
| Array | `product.tags` | Zero-based indexing; loops usually use `for` |
| Empty drop | `empty` | Special empty value; narrower than `blank` |

### Truthiness trap

In JavaScript, `""`, `0`, and `[]` are falsy. In Liquid, **only `nil` and `false` are falsy**.

```liquid
{% assign badge = section.settings.badge_text %} {%- comment -%} may be "" {%- endcomment -%}

{% if badge %}
  {%- comment -%} BUG: an empty string is truthy, so this runs {%- endcomment -%}
  <span class="badge">{{ badge }}</span>
{% endif %}

{% if badge != blank %}
  <span class="badge">{{ badge | escape }}</span>
{% endif %}
```

Use `blank` for merchant-entered text and optional data. Use `empty` when you specifically mean an empty string or array. Check the object's documented behavior when the distinction matters.

## 4. Objects and access

Objects are the Shopify data model: `product`, `collection`, `cart`, `section`, `block`, `shop`, `settings`, metafields, and so on.

```liquid
{{ product.title }}
{{ product.selected_or_first_available_variant.price | money }}
{{ collection.products[0].url }}
{{ section.settings.heading }}
{{ settings.logo }}
```

- Dot notation works for simple keys: `product.title`.
- Bracket notation works for variables and handles: `pages['about-us'].url`, `product.metafields.custom['size']`.
- Handles with hyphens need brackets: `collections['new-arrivals']`.
- Metafield keys named `size`, `first`, or `last` **must** use bracket notation because those names collide with Liquid filters.
- Missing objects generally return `nil` and render blank. A blank result is not proof that the code is correct.
- Liquid has no optional chaining and no arbitrary object methods. You read documented properties; you do not call `product.getPrice()`.

## 5. Variables and scope

```liquid
{% assign card_title = product.title | default: 'Untitled' %}
{% capture card_label %}Card: {{ card_title }}{% endcapture %}
```

- `assign` creates a variable in the current scope.
- `capture` builds a string from rendered output. Avoid wrapping large blocks in `capture`; it adds work and makes debugging harder.
- A variable created in a section is not automatically available inside a rendered snippet.
- `render` creates an isolated scope. Pass what the snippet needs:

```liquid
{% render 'learning-product-card',
  product: product,
  badge: block.settings.badge,
  loading: 'lazy'
%}
```

Inside the snippet, use the passed variables. Do not rely on a surrounding `{% assign %}` with the same name.

Prefer `render` over legacy `include`. `render` makes data dependencies visible and prevents accidental variable leakage.

## 6. Tags you will use constantly

### Control flow

```liquid
{% if product.available %}
  <span>In stock</span>
{% elsif product.price < 10000 %}
  <span>Low-price item</span>
{% else %}
  <span>Unavailable</span>
{% endif %}

{% unless section.settings.show_heading %}
  ...
{% endunless %}

{% case template.name %}
  {% when 'product' %}
    ...
  {% when 'collection', 'search' %}
    ...
  {% else %}
    ...
{% endcase %}
```

Liquid operators evaluate from **right to left**, and parentheses are invalid inside tags.

```liquid
{% if true and false or true %}
  {%- comment -%} Evaluates as: true and (false or true) {%- endcomment -%}
{% endif %}
```

When logic becomes hard to read, assign intermediate booleans rather than nesting one enormous expression.

### Loops

```liquid
{% for product in collection.products limit: 4 %}
  <li>{{ product.title | escape }}</li>
{% else %}
  <li>No products found.</li>
{% endfor %}
```

- `forloop.index` starts at 1; `forloop.index0` starts at 0.
- Use `limit`, `offset`, and `reversed` deliberately.
- Prefer a documented collection over iterating an unbounded global array.
- Do not hide expensive work inside nested loops. This matters most with metafield/metaobject lookups.
- Avoid rendering enormous DOM lists. Pagination or progressive disclosure is usually better.

### Rendering snippets

```liquid
{% render 'price', product: product, use_variant: true %}
```

Rules that prevent most snippet bugs:

- Pass every dependency explicitly.
- Use LiquidDoc at the top of reusable snippets.
- Do not assume the caller's variables exist.
- A snippet is not a React component; it does not own state or effects.

### Section assets and schema

```liquid
{% stylesheet %}
  .learning-grid { display: grid; }
{% endstylesheet %}

{% schema %}
{
  "name": "Learning section",
  "settings": [],
  "presets": [{ "name": "Learning section" }]
}
{% endschema %}
```

- `{% schema %}` must be valid JSON within the Liquid file.
- A preset makes the section available to merchants in the theme editor.
- Section `{% stylesheet %}` and `{% javascript %}` assets are tied to the section rather than global assets. Use them deliberately and measure the effect.
- Schema labels should be merchant language, not developer jargon.

## 7. Filters

Filters transform values with a pipe:

```liquid
{{ product.title | escape }}
{{ product.price | money }}
{{ section.settings.heading | strip | default: 'Featured products' }}
{{ product.featured_image | image_url: width: 720 | image_tag: loading: 'lazy' }}
```

Filters apply left to right. Named filter arguments use `key: value`.

High-value filters in this phase:

| Filter | Use | Caution |
| --- | --- | --- |
| `default` | Fallback for nil/empty-like value | `default` treats `false` specially; pass `allow_false: true` when needed |
| `escape` | HTML-escape text | Escape once; do not double-escape deliberately |
| `strip` | Trim whitespace | Useful before `blank` checks |
| `money` | Format money | Currency/locale context matters |
| `image_url` | Generate CDN image URL with dimensions | Use `width`, not manual URL string building |
| `image_tag` | Build `<img>` with responsive sources and dimensions | One call is more efficient than manual `srcset` |
| `asset_url` | Reference theme assets | Do not hard-code CDN domains |
| `stylesheet_tag` | Emit a stylesheet link | Understand preload and render-blocking effects |
| `t` | Translate a locale key | Keys must exist in locale files |

### Escaping is not automatic

Liquid does not automatically HTML-escape output. When content is inserted into HTML text or an attribute, escape it:

```liquid
<h2>{{ section.settings.heading | escape }}</h2>
<a href="{{ product.url }}" aria-label="{{ product.title | escape }}">
  {{ product.title | escape }}
</a>
```

For JSON embedded in JavaScript, use Shopify's `json` filter and do not hand-build strings.

### Images

Use the Shopify image pipeline:

```liquid
{% assign image = product.featured_image %}
{% assign alt_text = image.alt | default: product.title %}

{{ image
  | image_url: width: 960
  | image_tag:
      widths: '240, 360, 480, 720, 960',
      sizes: '(min-width: 990px) 25vw, 50vw',
      loading: 'lazy',
      alt: alt_text
}}
```

Why this pattern matters:

- Shopify generates CDN URLs and format negotiation.
- `image_tag` adds width and height attributes, reducing layout shift.
- `srcset` lets the browser choose a smaller candidate on mobile.
- `sizes` must match the real rendered layout or the browser chooses badly.
- Never lazy-load the actual LCP image. For an above-the-fold hero, use eager loading and evaluate `fetchpriority`/preload with measurement.

## 8. Liquid control flow is not application logic

Liquid is intentionally limited. It is not a place for business rules, authentication, pricing calculations, or complex data transformations.

Common consequences:

- Complex conditionals become unreadable because there are no parentheses.
- Data modeling belongs in metafields/metaobjects, not string parsing in Liquid.
- Interaction logic belongs in JavaScript, but server-rendered HTML should remain useful without it.
- Collection filtering and sorting should use Shopify's storefront filtering and pagination, not a full in-memory Liquid loop when the dataset can grow.

## 9. Performance mental model

Liquid executes on Shopify's servers before the response is sent. Slow Liquid contributes to TTFB; it does not show up as browser JavaScript time.

The main risks:

| Pattern | Cost | Safer approach |
| --- | --- | --- |
| Nested loops over large collections | CPU and repeated object access | Limit, paginate, restructure data |
| Metafield access inside loops | Repeated backend lookups | Read once outside the loop |
| Unpaginated metaobject loops | Capped but still expensive | Limit entries; paginate only when necessary |
| Many `render` calls with large snippets | Per-render overhead | Render only what is visible; reuse simple markup |
| Huge `capture` blocks | Extra string construction | Render normally or move logic to a snippet |
| Complex templates with repeated lookups | TTFB | Assign reusable values; simplify branching |
| Huge DOM from loops | Browser rendering cost | Pagination, disclosure, or fewer items |

Theme Check catches some static problems. Shopify Theme Inspector is needed to attribute real rendering time.

## 10. Shopify-specific traps

| Trap | Why it hurts | Fix |
| --- | --- | --- |
| Treating `""` as falsy | Empty badge/heading renders | Compare with `blank` |
| Using `include` casually | Implicit access and variable leakage | Use `render` with explicit params |
| Writing JSON template logic | JSON templates only compose sections/settings | Put logic in a section or snippet |
| Editing `settings_data.json` manually | Merchant settings can be overwritten and schema relationships break | Edit schema/defaults, let the editor write data |
| Hard-coding `/cdn/shop/...` URLs | Breaks across shops and bypasses filters | Use `asset_url`, `image_url`, `image_tag` |
| Manual `srcset` in Liquid | More Liquid calls and easy mistakes | Use one `image_tag` call |
| Lazy-loading every image | Can delay the LCP image | Eager-load the actual LCP image |
| Rendering a section only with hardcoded data | Merchant cannot customize it | Add settings, blocks, and presets |
| Assuming a clean Theme Check means it works | Static analysis cannot see layout or runtime | Preview and test in a browser |

## 11. Comprehension check

Answer these before using the solution:

1. Why is `{% if section.settings.badge %}` unreliable when the badge setting is empty?
2. Why does a variable assigned in a section disappear inside a snippet rendered with `render`?
3. What is the difference between a JSON template and a section?
4. When should a value be passed to a snippet versus read as a global?
5. Why can `image_tag` be both more maintainable and faster than hand-written `<img srcset>` markup?
6. Why is moving a metafield lookup outside a loop a TTFB concern rather than a JavaScript concern?
7. What is one thing Liquid should never be used for in a modern Shopify theme?

Answers are in the lab 01 solution notes and will be reviewed in the next session.

## 12. Current official reading

- [Liquid reference](https://shopify.dev/docs/api/liquid)
- [Liquid basics](https://shopify.dev/docs/api/liquid/basics)
- [Tags](https://shopify.dev/docs/api/liquid/tags)
- [Filters](https://shopify.dev/docs/api/liquid/filters)
- [Snippets](https://shopify.dev/docs/storefronts/themes/architecture/snippets)
- [LiquidDoc](https://shopify.dev/docs/storefronts/themes/tools/liquid-doc)

Do not use an undated Liquid cheat sheet as the authority for truthiness, scoping, or metafield performance. Verify against the current reference.
