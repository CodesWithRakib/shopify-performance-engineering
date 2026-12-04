# Performance experiment <ID>: <short question>

Status: Planned | Running | Complete | Inconclusive | Abandoned  
Date: YYYY-MM-DD  
Owner: <name>  
Related finding: <link or "none">

> Follow [the measurement protocol](../measurement-protocol.md). Replace every placeholder. "Not measured" is a valid entry; an invented number is not.

## 1. Question

<One specific, answerable question. Example: "Does eager-loading the first product card image reduce LCP on the collection template at the mobile profile without increasing total image bytes?">

## 2. Hypothesis and mechanism

**Hypothesis:** <What should change and in which direction.>

**Mechanism:** <Why the change should affect the metric. Name the browser or server phase: discovery, priority, download, parse, render, layout, main-thread processing, presentation.>

**Falsification:** <What result would show the hypothesis is wrong or unsupported?>

## 3. Conditions

| Field | Value |
| --- | --- |
| Experiment ID | <ID> |
| Store / environment | <development / preview / production> |
| URL / template | <exact URL and template> |
| Theme name and ID | <name and numeric ID> |
| Theme role | <development / unpublished / live> |
| Theme commit | <SHA or version> |
| Content state | <products, collection size, cart, currency, market, consent> |
| Apps / embeds | <list and enabled state> |
| Date and time | <ISO date, timezone> |
| Device / viewport | <exact profile> |
| Network profile | <bandwidth, latency, packet loss> |
| CPU throttling | <multiplier> |
| Cache state | <cold / warm and clearing method> |
| Browser and version | <exact> |
| Measurement tool and version | <Lighthouse, WebPageTest, DevTools, Theme Inspector> |
| Extensions | <none, or list> |
| Run count | <number> |
| Known anomalies | <Windows Update, VPN, app incident, etc.> |

## 4. Baseline

### 4.1 Lab runs

| Run | LCP (s) | CLS | TBT (ms) | TTFB (ms) | Notes |
| --- | ---: | ---: | ---: | ---: | --- |
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |
| 5 | | | | | |
| **Median** | | | | | |
| **Range** | | | | | |

Add or remove metric columns to match the question. Do not add columns that were not measured.

### 4.2 Field data

| Source | Window | Segment | Metric | p75 | Notes |
| --- | --- | --- | --- | ---: | --- |
| <CrUX / RUM / none> | <date range> | <mobile / desktop / origin / page> | <metric> | | <coverage and lag> |

Field data is optional only if it is genuinely unavailable. Do not replace it with a lab result and relabel it.

### 4.3 Diagnostics

- LCP element and LCP resource:
- Resource priority and discovery point:
- Selected image candidate and transferred bytes:
- Layout-shift sources:
- Long tasks and interaction traces:
- Server timing / Theme Inspector profile:
- Waterfall or trace path:

## 5. Change

**One logical change group:**

<Describe the change. A group may contain the coordinated parts of one fix, such as adding dimensions and responsive sources to the same image. It must not bundle unrelated app removal, font changes, and image changes.>

**Files or settings changed:**

- `<path or setting>`
- `<path or setting>`

**Deployment / activation:**

<How the variant was served. State whether the baseline and variant used the same content, apps, and cache treatment.>

**Rollback:**

<Revert commit, restore previous theme, disable setting, re-enable app.>

## 6. Correctness checks before measuring

- [ ] Content renders and is complete.
- [ ] Prices, variants, and cart behavior are unchanged.
- [ ] Keyboard access and focus order are unchanged or improved.
- [ ] No new console errors.
- [ ] No new Theme Check errors or warnings.
- [ ] No visual regression at 320 px and desktop width.
- [ ] No-JavaScript baseline still works where relevant.
- [ ] Analytics and consent behavior are unchanged.

Do not measure a variant that has not passed these checks.

## 7. Variant results

### 7.1 Lab runs

| Run | LCP (s) | CLS | TBT (ms) | TTFB (ms) | Notes |
| --- | ---: | ---: | ---: | ---: | --- |
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |
| 5 | | | | | |
| **Median** | | | | | |
| **Range** | | | | | |

### 7.2 Comparison

| Metric | Baseline median | Variant median | Absolute difference | Relative difference | Interpretation |
| --- | ---: | ---: | ---: | ---: | --- |
| <metric> | | | | | |

Compare diagnostics as well as scores:

- requests and transferred bytes;
- LCP element and resource;
- long tasks and main-thread time;
- layout shifts;
- server response or Liquid render time;
- unexpected third-party or resource changes.

## 8. Decision

Check exactly one:

- [ ] **Supported improvement** — repeated results support the hypothesis and the mechanism is visible.
- [ ] **No meaningful change** — results are within run-to-run variation or the diagnostic did not move.
- [ ] **Regression** — the variant is worse under comparable conditions.
- [ ] **Inconclusive** — noise, confounders, or insufficient runs prevent a defensible conclusion.

**Reasoning:**

<Explain the decision using medians, ranges, and diagnostics. State whether the change is practically meaningful, not just numerically different.>

## 9. Trade-offs

- <User experience, visual quality, merchant control, accessibility, business behavior, maintenance cost.>
- <What was made slower, later, or less available?>
- <Which resources now compete for bandwidth or priority?>

## 10. Limitations

- <What could not be controlled?>
- <What is lab-only and not evidence of field improvement?>
- <What may differ on real devices, markets, or traffic patterns?>
- <What remains uncertain?>

## 11. Artifacts

```text
evidence/YYYY-MM-DD/<experiment-id>/
  conditions.md
  baseline/
    lighthouse-run-01.json
    lighthouse-run-02.json
    trace.json
    waterfall.png
    screenshot-mobile.png
  variant/
    ...
  results.md
```

- Conditions:
- Baseline artifacts:
- Variant artifacts:
- Trace/video storage location:

## 12. Next action

<Ship, iterate, revert, collect more runs, instrument field data, or stop. Include the owner and date.>

## 13. Honesty statement

- [ ] No result was estimated, fabricated, or copied from another storefront.
- [ ] Lab data and field data are labelled separately.
- [ ] Baseline and variant used the same conditions and run count.
- [ ] Negative or inconclusive results are reported.
- [ ] No demo result is presented as a client outcome.
