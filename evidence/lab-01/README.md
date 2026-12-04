# Lab 01 Theme Check evidence

Date: 2026-12-04  
Tool: Shopify CLI 5.2.1, bundled Theme Check  
Theme: Dawn 16.2.0 (`5b0862a30e0f4dd4663d685815b02192263d2efe`) plus lab 01  
Command:

```powershell
pnpm exec shopify theme check --path theme/dawn-learning --output json
```

## Result

| Measure | Value |
| --- | ---: |
| Files inspected | 200 |
| Errors | 0 |
| Warnings | 27 |
| Info | 0 |
| Default Theme Check exit | 0 |
| Issues in `learning-product-spotlight.liquid` | 0 |
| Issues in `learning-product-card.liquid` | 0 |

The 27-warning set is identical to the pristine Dawn 16.2.0 baseline recorded in `../baseline/theme-check-pristine-dawn-16.2.0.json`. The baseline inspected 198 files; lab 01 adds two files and no new offenses.

The first lab run also found one new error: the section schema name exceeded Theme Check's 25-character limit. The name was shortened to `Learning spotlight`; the result above is from the passing rerun.

## Interpretation

- The new files pass the default static checks with no added errors or warnings.
- The theme is not warning-free; inherited Dawn warnings remain.
- `valid: true` in the JSON means the selected fail level passed. It is not evidence of visual correctness, accessibility, editor behavior, image selection, or performance.
- No storefront preview, browser render, Lighthouse run, or field measurement has occurred.

Raw output: `theme-check-lab-01.json`.
