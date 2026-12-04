# Performance measurement protocol

Status: draft, waiting for a previewable storefront.  
This protocol applies to Phase 2 and Phase 3. It must not be replaced by one-off Lighthouse screenshots.

## Non-negotiable rules

1. **No invented numbers.** If a test was not run, write “not measured.”
2. **Lab data is not field data.** Lighthouse does not measure your customers' INP.
3. **One logical change group per experiment.** Do not bundle images, fonts, and app removal and attribute the total change to one cause.
4. **Record conditions before results.** URL, template, theme version, apps, device, network, cache, date, and tool versions.
5. **Repeat the baseline and the variant.** A single run is not evidence.
6. **Report the distribution, not just the best run.** Use the median and note the range.
7. **Keep failed hypotheses.** A rejected optimization is useful evidence.
8. **Measure the user experience, not only the score.** Lighthouse Performance is a diagnostic summary, not a business outcome.
9. **Preserve functionality and accessibility.** A faster broken page is not an improvement.
10. **Do not test in the theme editor iframe.** Test the storefront preview.

## Definitions

### Lab data

Synthetic tests under defined conditions: Lighthouse, Chrome Performance panel, WebPageTest, PageSpeed Insights lab section. Useful for diagnosis and controlled comparisons. It cannot tell you how real customers experienced the site.

### Field data

Aggregated measurements from real users, usually the 75th percentile of page loads: Chrome UX Report (CrUX), PageSpeed Insights field section, or another RUM source. Requires sufficient traffic and coverage. It answers “how are users actually experiencing this origin or page?”

Lab and field can disagree. Both can be valid.

### Core Web Vitals thresholds

These are standard web-vitals thresholds; verify them against the sources in [references.md](references.md) before an audit.

| Metric | Good | Needs improvement | Poor |
| --- | --- | --- | --- |
| LCP | ≤ 2.5 s | > 2.5 s to ≤ 4.0 s | > 4.0 s |
| CLS | ≤ 0.1 | > 0.1 to ≤ 0.25 | > 0.25 |
| INP | ≤ 200 ms | > 200 ms to ≤ 500 ms | > 500 ms |
| TTFB (diagnostic) | ≤ 800 ms | > 800 ms to ≤ 1.8 s | > 1.8 s |

Thresholds are evaluated at the 75th percentile of page loads, separately for mobile and desktop. A “good” lab run does not prove the field metric is good.

## Tool roles

| Tool | Use | Limitations |
| --- | --- | --- |
| Chrome DevTools Performance | Diagnose long tasks, LCP phases, layout shifts, INP interactions | One machine, one profile; noisy unless controlled |
| Lighthouse in DevTools | Lab audit and diagnostics; screenshot filmstrip; accessibility pass | Simulated throttling, single page, variable runs |
| PageSpeed Insights | Lab plus CrUX field data when available | Field data may be unavailable for low-traffic pages |
| WebPageTest | Repeatable runs, connection profiles, filmstrip, request waterfall | External queue and network variability |
| Shopify Theme Inspector | Liquid rendering profile and TTFB attribution | Requires a preview theme and extension |
| Web Vitals extension | Per-interaction and page-load vitals during manual testing | Not a substitute for field data |
| Theme Check | Static warnings and performance heuristics | Cannot measure runtime cost |

Record the exact versions of Chrome, Lighthouse, WebPageTest, and Theme Check. Chrome auto-updates; two tests weeks apart may not use the same engine.

## Test environment record

Copy this block into every experiment:

```text
Experiment ID:
Date/time:
Tester:
Store:
Theme name and ID:
Theme role (development/unpublished/published):
Theme commit:
Template / URL:
Page state (products, collection size, cart state, currency, market):
Apps installed and app embeds enabled:
Consent/banner state:
Device profile:
Viewport:
Network profile:
CPU throttling:
Cache state (cold/warm):
Browser and version:
Lighthouse / WebPageTest version:
Extensions enabled (should be none):
Run count:
Notes / anomalies:
```

### Browser hygiene

- Use a dedicated Chrome profile with no extensions for measurements.
- Close unrelated tabs, Docker containers, game launchers, and CPU-heavy applications.
- Do not measure battery-saver mode.
- Use the same power profile for baseline and comparison.
- Record whether a VPN or proxy is active.
- Disable browser extensions that alter pages, fonts, or requests.
- Avoid measuring while Windows Update, indexing, or downloads are active.

### Storefront hygiene

- Use a consistent theme, preferably an unpublished preview theme.
- Freeze content changes during a comparison.
- Use the same product, collection size, image set, and apps.
- Clear or standardize app caches and Shopify caches where possible.
- Do not compare editor preview with a published storefront.
- Note whether your development theme's preview URL or password gate adds overhead.
- Use a fresh cart state unless testing cart behavior.
- Note personalized content, markets, geolocation, and A/B tests.

## Standard experiment workflow

### 1. Define the question

Bad: “Improve performance.”  
Good: “Does lazy-loading below-the-fold product images reduce initial image bytes without changing the LCP image timing on the collection page at mobile width?”

### 2. Capture the baseline

Minimum:

- Lighthouse mobile lab run, 5 runs, same settings, report each run and median.
- Performance panel trace for at least 1 cold page load.
- Network waterfall with request sizes and priorities.
- Screenshot or screen recording for visual regressions.
- Existing field data if available; otherwise “no field data available.”

Recommended when the question is network-heavy:

- WebPageTest, 3 runs, mobile profile, same location.
- Filmstrip and request waterfall.

### 3. Form a hypothesis with a mechanism

Example: “The hero image is discovered late because it is inserted by an app after hydration. Preloading the actual LCP asset or rendering it in Liquid should move discovery earlier and reduce LCP.”

A hypothesis must explain **why** the change should affect a metric.

### 4. Implement one logical group

A logical group may contain several lines of one fix: e.g., provide width/height and responsive sources for the same image. Do not combine that with removing three apps.

### 5. Validate correctness

Before measuring:

- content still renders;
- interactions still work;
- keyboard access still works;
- no console errors;
- no new Theme Check errors or warnings;
- no visual regression at mobile and desktop;
- prices, variants, and cart behavior still work.

### 6. Repeat measurements

Use the same conditions and run count. Compare:

- median and spread for each metric;
- relevant diagnostic changes, not only the score;
- network requests and bytes;
- long tasks and interaction traces;
- visual stability;
- unexpected resource or third-party changes.

### 7. Decide

Possible outcomes:

- supported improvement;
- no meaningful change;
- regression;
- inconclusive due to noise or confounders.

All four are valid. Do not turn an inconclusive result into a success story.

### 8. Record trade-offs

Examples:

- Removing a recommendation app may reduce INP but lower revenue.
- Deferring a chat widget may delay chat availability.
- A smaller hero image may reduce LCP but soften visual quality.
- Preloading one resource can displace another from Shopify's preload budget.
- Removing an animation may change brand feel.

## Sampling and variability

- Lighthouse scores vary between runs. Use repeated runs and medians.
- First load and repeat load differ. Declare which one you measure.
- CDN cache state, A/B tests, and app scripts are common confounders.
- A change smaller than normal run-to-run variation is not evidence of improvement.
- If the median moves but the range overlaps heavily, call the result uncertain.
- Report the full range when the variance is large.

Suggested minimum for lab comparisons:

- 5 Lighthouse runs per variant on the same machine and profile;
- 3 WebPageTest runs per variant when using a remote service;
- 1–3 Performance panel traces for mechanism, not score averaging.

This is a practical minimum, not statistical proof.

## Field data protocol

When field data exists:

1. Record the date range and device segment.
2. Record whether the data is origin-level or page-level.
3. Record the percentile being used (usually 75th).
4. Do not compare a single page's lab result with an origin's field result and call it a delta.
5. Identify site changes and app changes in the date range.
6. Segment mobile and desktop; do not average them into one number.
7. Note that CrUX may lag recent deployments.
8. Use field data to prioritize; use lab data to diagnose.

## Image experiment specifics

Record:

- intrinsic dimensions and file size of the delivered image;
- request URL and format (AVIF/WebP/JPEG/PNG);
- `srcset` candidates and `sizes` value;
- selected resource at the test viewport;
- `loading`, `fetchpriority`, and preload attributes;
- whether the image is the actual LCP element;
- LCP element and LCP resource in the trace;
- CLS contribution from media.

Do not claim “image optimization improved LCP” unless the LCP element and its timing changed, or you are reporting a bounded lab experiment with a clear mechanism.

## JavaScript/INP experiment specifics

Record:

- script URL, transfer size, decoded size, and initiator;
- third-party or first-party ownership;
- blocking versus deferred/async behavior;
- main-thread tasks and total blocking time;
- the interaction tested, input delay, processing duration, and presentation delay;
- whether the interaction ran while the page was still loading;
- INP is a field metric; use lab interaction traces and TBT as diagnostic proxies only.

## TTFB/Liquid experiment specifics

Record:

- template and URL parameters;
- Theme Inspector profile or server timing data;
- collection/product counts;
- loops, nested loops, and metafield/metaobject access;
- app embeds active;
- market, currency, language, and personalization;
- cache state;
- template render timings before and after.

## Evidence naming

Use stable, sortable names:

```text
evidence/
  YYYY-MM-DD/
    <experiment-id>/
      conditions.md
      baseline/
        lighthouse-run-01.json
        lighthouse-run-02.json
        performance-trace.json
        waterfall.png
        screenshot-mobile.png
      variant/
        ...
      results.md
```

Commit small evidence such as JSON and notes. Store very large traces or videos according to the project's Git policy; never commit secrets.

## Required experiment report

Use [templates/performance-experiment.md](templates/performance-experiment.md). Every report must include:

- question and hypothesis;
- conditions;
- baseline result;
- change description;
- repeat results;
- interpretation;
- trade-offs;
- limitations;
- next action.

## Stop conditions

Pause the experiment and fix the test setup if:

- the page changes during the run;
- apps load inconsistently;
- the test URL redirects or varies by market;
- the console has errors;
- the baseline itself cannot be reproduced within a reasonable range;
- the change breaks functionality or accessibility;
- the only evidence is a single Lighthouse score.

## Honesty clause

“No measurable improvement” is a valid outcome. A performance engineer's credibility comes from accurate attribution, not from always producing a win.
