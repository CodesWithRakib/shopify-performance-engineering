# Lab 01 — Product spotlight section

Status: source complete; runtime acceptance blocked on store access  
Date: 2026-12-04  
Estimated effort: 90–150 minutes for the first attempt  
Type: guided lab, not the Phase 1 assessment

## Why this lab exists

This is the smallest useful Shopify section that exercises the Phase 1 fundamentals together:

- a JSON-template-compatible section with merchant settings and repeatable blocks;
- a reusable snippet with an explicit data contract and LiquidDoc;
- responsive Shopify images rather than hand-built CDN URLs;
- accessible, server-rendered HTML with no JavaScript;
- CSS that responds to the storefront's color schemes and viewport;
- a static quality gate before a storefront preview exists.

The goal is not to copy Dawn's product card. The goal is to be able to explain every decision in this section and then build a different section without a reference implementation.

## Merchant brief

A merchant wants a "Product spotlight" area on the home page. It should show one to three products that an editor chooses. Each product needs an optional short badge such as "New" or "Limited". The section needs a heading, an optional introduction, a color scheme, and adjustable vertical padding.

The merchant also needs to add the section from the theme editor, reorder products, and remove the whole section without a developer. The content must be useful before JavaScript loads.

## Required behavior

1. The section is valid in a JSON template and has a preset so it appears in the editor's Add section menu.
2. It has a heading, rich-text introduction, color-scheme picker, and top/bottom padding settings.
3. It supports a maximum of three product blocks. Each block selects a product and accepts an optional badge.
4. Each card is rendered through a reusable snippet. The snippet documents its parameters with LiquidDoc.
5. Blocks render with `block.shopify_attributes` so the editor can select and reorder them.
6. The layout is one column below 600 px, two columns from 600–989 px, and three columns at 990 px and above.
7. Product images use `image_url` and `image_tag`, with meaningful `widths` and `sizes`, intrinsic dimensions where Shopify provides them, and a stable media box to avoid layout shift.
8. A product with no featured image gets a placeholder instead of a broken image.
9. Price, sale price, and sold-out state are understandable in text, not only color or strikethrough.
10. The card has a clear keyboard focus state, and the whole card can be activated by its title link.
11. Empty blocks and a section with no selected products do not produce a broken public storefront. In the theme editor, show a short instruction instead.
12. No JavaScript, no new dependencies, and no edits to Dawn's existing core files.
13. `pnpm theme:check` must add no errors or warnings in the new files compared with the pristine Dawn baseline.

## Constraints and non-goals

- Do not connect to a store for this attempt; the runtime gate is deliberately separate.
- Do not change `layout/theme.liquid`, `templates/index.json`, or Dawn's existing sections/snippets.
- Do not add a quick-add button, variant picker, carousel, or JavaScript behavior. Those are later exercises.
- Do not claim that the section is fast, accessible, or visually correct until it has been previewed and tested.
- Do not use a hard-coded `/cdn/shop/...` URL or a remote placeholder service.
- Do not copy the solution before writing your own schema and snippet contract.

## Files

Implement in the learning theme:

```text
theme/dawn-learning/
├── sections/learning-product-spotlight.liquid
└── snippets/learning-product-card.liquid
```

The reference implementation is in those files. Read this brief and make your own attempt first; then use [the worked solution](01-product-spotlight-solution.md) to compare reasoning, not just markup.

## Suggested working sequence

### 1. Trace the render path

Before writing code, answer these from the Dawn source:

- Which layout wraps a JSON template?
- How does `templates/index.json` choose a section type?
- Where does a section's schema become editor settings?
- Which object gives a block its editor selection attributes?

Relevant reading: [Theme architecture](../theme-architecture.md) and [Dawn architecture](../dawn-architecture.md).

### 2. Design the data contract

Write down, in your notes:

- what is section-level content;
- what is block-level content;
- what the snippet needs from its caller;
- which values are presentation choices and which are merchant content.

Do this before choosing CSS classes. A clear data model prevents a section from becoming a pile of unrelated settings.

### 3. Build the snippet boundary

Draft the snippet parameters and LiquidDoc first. Decide:

- the parameter types and defaults;
- what happens when the product is blank;
- how image alt text is chosen;
- which strings come from existing locale keys;
- which values the snippet must not read from an implicit parent scope.

### 4. Build the section shell

Add the section wrapper, heading relationship, color-scheme wrapper, block loop, preset, and empty-editor state. Use `section.id` for instance-scoped classes and IDs.

### 5. Add responsive presentation

Use CSS Grid for the column changes. Reserve image space with `aspect-ratio`. Include a visible focus treatment and a reduced-motion path. Do not add JavaScript for hover or layout.

### 6. Validate statically

```powershell
pnpm theme:check
```

Compare the summary and the issue list with `evidence/baseline/theme-check-pristine-dawn-16.2.0.json`. An inherited warning is not a new defect, but a new warning in a learning file is.

### 7. Review limitations

Write a short note answering:

- What did Theme Check not verify?
- Which claims require a browser?
- Which choice is a heuristic rather than a measured optimization?
- What would you test first on a development store?

## Acceptance checklist

Use this after your attempt, not as a substitute for it.

- [ ] Section has a valid schema, a preset, and no more than three blocks.
- [ ] Settings and blocks are understandable to a merchant without CSS knowledge.
- [ ] Heading ID is unique per section instance.
- [ ] `block.shopify_attributes` is present on each block wrapper.
- [ ] The snippet receives explicit parameters and has LiquidDoc.
- [ ] Blank products do not render an empty card or an empty public list.
- [ ] Image markup uses Shopify image filters, not a hard-coded CDN URL.
- [ ] The media box has stable dimensions and the image has useful alt text.
- [ ] Price and sale semantics are available to assistive technology.
- [ ] Keyboard focus is visible and not clipped by overflow.
- [ ] Layout works at 320 px, tablet, and desktop widths after preview.
- [ ] No JavaScript or new dependency was added.
- [ ] Theme Check adds no errors or warnings in the new files.
- [ ] No runtime, accessibility, Lighthouse, or Core Web Vitals claim has been invented.

## Five comprehension questions

Answer these in your own words before opening the solution.

1. The section checks `has_products` before rendering the `<ul>`. What would the storefront and editor experience look like without that check, and why is `block.settings.product != blank` safer than relying on a truthy setting?
2. Why should the section pass `product`, `badge`, and `loading` into `render` explicitly? What does `render` isolate, and how does the explicit contract help when the snippet is reused elsewhere?
3. Why is `section.settings.heading` escaped while `section.settings.intro` is printed without `escape`? Which setting type makes that difference safe, and what would go wrong if the treatment were reversed?
4. What problem does each part of the image pipeline solve: `image_url`, `image_tag`, `widths`, `sizes`, `aspect-ratio`, and `object-fit`? Which of those effects can only be confirmed in a browser?
5. Why is `section.index <= 2` a loading heuristic rather than proof that the images should be eager-loaded? What evidence would Phase 2 need before calling a change an LCP optimization, and how could eager loading hurt?

## What to bring back

For review, provide:

- your Liquid files or a diff;
- the Theme Check summary and any new-file issues;
- your answers to the five questions;
- a list of assumptions that only a preview can test;
- one thing you would simplify or change after reading the solution.

Do not paste store credentials into a document or chat. Preview authorization is handled separately through the CLI's browser login or a Theme Access token kept outside the repository.

## Sources

- [Sections](https://shopify.dev/docs/storefronts/themes/architecture/sections)
- [Blocks](https://shopify.dev/docs/storefronts/themes/architecture/blocks)
- [Snippets](https://shopify.dev/docs/storefronts/themes/architecture/snippets)
- [LiquidDoc](https://shopify.dev/docs/storefronts/themes/tools/liquid-doc)
- [Responsive images](https://shopify.dev/docs/storefronts/themes/best-practices/performance/use-responsive-images)
- [Shopify image filters](https://shopify.dev/docs/storefronts/themes/best-practices/performance/use-shopify-image-filters-efficiently)
- [Theme editor integration](https://shopify.dev/docs/storefronts/themes/best-practices/editor/integrate-sections-and-blocks)
