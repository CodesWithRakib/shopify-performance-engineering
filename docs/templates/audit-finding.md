# Audit finding <ID>: <short title>

Status: Draft | Verified | Accepted | Rejected | Deferred  
Date opened: YYYY-MM-DD  
Last updated: YYYY-MM-DD  
Owner: <name>

> Copy this file for each finding. Replace every placeholder. If a value is unknown or a test was not run, write "not measured" or "unknown" rather than estimating.

## 1. Executive summary

<Three to five sentences. State the observed problem, the affected user or template, the evidence, the recommended action, and the confidence level. Do not lead with a Lighthouse score.>

## 2. Scope and evidence conditions

| Field | Value |
| --- | --- |
| Store / environment | <development / preview / production origin> |
| URL | <exact URL, including query parameters that affect output> |
| Template | <e.g. product, collection, index> |
| Theme name and ID | <name and numeric ID> |
| Theme role | <development / unpublished / live> |
| Theme commit | <commit SHA or exact version> |
| Date and time | <ISO date and timezone> |
| Device and viewport | <e.g. emulated Moto G Power, 412 x 915> |
| Network and CPU | <e.g. Lighthouse mobile default; DevTools 4x CPU slowdown> |
| Cache state | <cold / warm; how cache was cleared> |
| Browser and version | <exact version> |
| Tool and version | <Lighthouse, PageSpeed Insights, WebPageTest, Theme Inspector, Theme Check> |
| Run count | <number> |
| Apps / tags active | <relevant app embeds, pixels, consent state> |
| Field data window | <date range and segment, or "none available"> |

## 3. Problem statement

<One paragraph in plain language. What is wrong, for whom, on which page and device, and under what conditions? Make it specific enough to be falsifiable.>

## 4. Evidence

### 4.1 Observations

| Evidence | What it shows | Location |
| --- | --- | --- |
| <trace / waterfall / screenshot / profile> | <fact, not interpretation> | `<relative path>` |

### 4.2 Measurements

| Metric or diagnostic | Baseline value | Unit | Sample / percentile | Notes |
| --- | ---: | --- | --- | --- |
| <LCP / CLS / INP / TTFB / bytes / tasks> | <value> | <ms, score, KiB> | <median of N lab runs / p75 field> | <conditions> |

Label every row as **lab** or **field**. Do not compare a single page's lab result with an origin-level field result as if they were the same measurement.

### 4.3 Reproduction

```text
1. <step>
2. <step>
3. <step>
Expected: <result>
Observed: <result>
```

## 5. Impact

### User and business severity

<High / Medium / Low. Explain the effect on visibility, conversion, accessibility, support cost, or trust. Severity is not the same as implementation priority.>

### Performance impact

<Which metric or mechanism is affected: discovery, download, render, layout stability, main-thread work, input latency, server response. State what is measured and what is inferred.>

### Affected population

<All users, mobile only, a market, a template, a customer segment, a particular app configuration.>

## 6. Attribution and root cause

**Category:** Theme code | App code | Merchant content | Shopify platform | Network | Measurement artifact

<Explain the mechanism and the evidence that attributes the issue to this category. Name the file, setting, app, script, image, or platform behavior. If attribution is uncertain, say so and list competing explanations.>

## 7. Recommendation

### Proposed change

<One logical change group. Include files or settings and the expected mechanism.>

### What not to do

<Rejected alternatives and why: e.g. preloading everything, removing an app without a business owner, lazy-loading the LCP image, hiding layout shift.>

### Acceptance criteria

- [ ] <Functional behavior preserved>
- [ ] <Accessibility behavior verified>
- [ ] <No new console errors or Theme Check issues>
- [ ] <Visual check at mobile and desktop widths>
- [ ] <Metric or diagnostic improves under repeated, comparable conditions, or the null result is reported>

### Expected effect

<State a hypothesis and its mechanism, not a guaranteed percentage. If an estimate is used, label it as an estimate and explain its basis.>

### Effort, risk, and rollback

| Field | Value |
| --- | --- |
| Complexity | <small / medium / large> |
| Regression risk | <low / medium / high; why> |
| Dependencies | <app owner, content change, platform limitation> |
| Rollback | <revert commit, restore theme, disable setting, restore app> |

## 8. Verification and actual result

| Item | Baseline | After change | Difference | Conditions |
| --- | ---: | ---: | ---: | --- |
| <metric> | <value> | <value> | <value> | <same profile and run count> |

- Decision: <supported improvement / no meaningful change / regression / inconclusive>
- Repeat count:
- Median and range:
- Side effects:
- Evidence path:

## 9. Priority

Score severity and confidence independently.

| Dimension | Rating | Rationale |
| --- | --- | --- |
| User/business severity | <High / Medium / Low> | <why> |
| Implementation confidence | <High / Medium / Low> | <expected benefit vs effort and regression risk> |
| Priority | <P1 / P2 / P3 / defer> | <why> |

Do not hide an uncertain recommendation behind a single composite score.

## 10. Limitations and open questions

- <What could not be tested?>
- <What may change between lab, field, and production?>
- <Which confounders remain?>
- <What decision or access is needed next?>

## 11. References

- <Official source used for the definition or recommendation>
- <Related experiment or finding>
- <Trace, dashboard, or ticket>

## 12. Review

| Reviewer | Role | Decision | Date |
| --- | --- | --- | --- |
| <name> | <merchant / developer / owner> | <accept / revise / reject> | <date> |
