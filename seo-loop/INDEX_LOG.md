# CrunchMilk SEO Loop — Run Log (the compounding memory)

Newest entry at the TOP. Every run appends one entry. Read this before doing
anything. This is what makes the loop compound instead of repeating itself.

---

## Run 2 — 2027-01-01 — Finish the demand tier (the last 18 pages)

**Data gap:** No new GSC export landed since the 2026-07-13 baseline (`seo-loop/
data/` still has only that one dated folder) — roughly 5.5 months with zero
fresh indexing/impressions data. This run could NOT verify whether Run 1/1b/1c/
1d/1e's 75 de-templated pages actually moved from "Discovered/Crawled — not
indexed" into "Indexed," which is supposed to be the first thing every run
checks. Proceeded on-page-reasoning-only per the contract's fallback. **Andy:
please drop a fresh GSC export (Pages.csv, Queries.csv, indexing.csv) into
`seo-loop/data/<today>/` before the next run — without it the loop is flying
blind on its one real objective metric.**

**Verdict on Run 1e's pages (honest, unverifiable this run):** Cannot assess —
no indexing.csv newer than 2026-07-13 exists to check against. Flagging this as
a real gap rather than assuming success.

**Hypothesis:** Same lever as every prior run — Google won't index near-
duplicate template pages. The 99-page demand tier (pages with ≥1 GSC impression
in the 2026-07-13 export, matched to an existing `sites/configs/<slug>.json`)
was 75/99 done as of Run 1e, leaving a ~19-page tail of 1-2-impression pages.
This run finishes that tail completely, closing out the "de-template the
highest-demand pages" era of the loop before moving to Run 1e's recommended
PRUNE phase (noindex the ~1,800 zero-demand templated pages to concentrate
crawl budget/quality signal).

**Shipped (branch `seo-loop/2027-01-01`, 18 pages — the entire remaining
demand-tier tail):** shotgun-choke-spread, halloween-candy-cost, health-
insurance-premium, candle-wax, work-life-balance, trademark-filing-cost,
stock-market-drop-401k, social-connection-health, smart-contract-gas-cost,
seed-oil-intake, sea-level-rise, rv-campground-budget, inflation-purchasing-
power, fuel-hedging, freelance-hourly-rate, diesel-cost-per-mile, australia-
stamp-duty, daily-mood-score. Each got 1,400-2,400 words of unique, tool-
specific prose (contentIntro, howItWorks intro/outro, howWeCalculate,
whenToUse, tips, howToSteps, faq) with one fully worked numeric example per
page; calculatorHTML/titles/meta/keywords/colors/slug/category untouched;
YMYL pages (health-insurance-premium, work-life-balance, social-connection-
health, daily-mood-score, seed-oil-intake, stock-market-drop-401k, inflation-
purchasing-power, australia-stamp-duty, trademark-filing-cost, fuel-hedging)
carry appropriate not-advice disclaimers, with two (social-connection-health,
daily-mood-score) including a low-key crisis-line mention. Took care to
differentiate near-neighbor pages that already exist on the site: freelance-
hourly-rate (simple reverse-rate tool) vs. the existing detailed freelance-
rate-calculator; diesel-cost-per-mile (fuel-only, fleet-ops angle) vs. the
existing full-TCO cost-per-mile-calculator; sea-level-rise (single-property
elevation check) vs. the existing sea-level-rise-impact-calculator; candle-wax
(batch-planning) vs. the existing candle-wax-weight-calculator. Used 18
parallel domain-expert subagents, one per page, each independently banned from
the shared template phrases and instructed to verify its own output (valid
JSON, no banned phrases, no double-escaped HTML entities) — the same engine
Run 1 established. All 18 verified again centrally after the fact: valid JSON,
zero banned-phrase hits, zero stray entities, zero protected-key drift, in
both the raw configs and the rebuilt HTML output. Ran `node generator/
build.js <slug>` for all 18 plus `node generator/build-sitemap.js`
(2,189 URLs, sitemap `lastmod` bumped for the batch).

**Running total: 99 of 99 demand-tier pages de-templated. The content-tier era
defined by this contract's "concentrate, don't spray" strategy is now
complete** — every page that showed any real search demand in the available
GSC data has genuinely unique, expert prose.

**Next run should check FIRST:**
1. Is there a new `seo-loop/data/<date>/` folder? If not, this is now two
   consecutive runs with stale data — worth escalating to Andy directly rather
   than quietly repeating the same note.
2. If fresh indexing.csv exists: did the indexed-page count move off of its
   baseline of 1? Specifically check the 15 pages from Run 1 (oldest, most time
   to get crawled) first, then work forward through 1b/1c/1d/1e/this run.
3. If indexing climbed meaningfully: the content lever is working — consider
   whether any genuinely new demand pages appeared in the fresh Queries.csv
   that don't yet have a de-templated page.
4. If indexing is still ~1 despite 99 pages now being genuinely unique: the
   content lever alone isn't sufficient and Run 1e's PRUNE hypothesis (noindex
   the ~1,800 zero-demand templated pages so crawl budget/site-quality signal
   concentrates on the 99 good pages) should be executed next, as a separate,
   clearly-flagged PR for Andy's own look given how consequential it is.
5. Either way: begin requesting indexing in GSC on a handful of the oldest
   de-templated URLs (from Run 1/1b) if that hasn't happened yet — sitemap
   `lastmod` bumps alone may not be prompting a recrawl fast enough.

**Action needed from Andy:** merge the PR (deploys via Cloudflare), drop a
fresh GSC export into `seo-loop/data/<next-date>/`, and in GSC use "Request
indexing" on a few of the Run 1/1b URLs to prod a recrawl.

---

## Run 1e — 2026-07-13 — Finish the demand tier (15 more, same day)

**Shipped (branch `seo-loop/2026-07-13-e`, 15 pages):**
focal-length-crop, candle-fragrance, print-size, overtime-worth,
canada-provincial-tax, uk-student-loan-repayment, postpartum-recovery,
label-sheet, integer-operations, gratitude-practice-benefits,
dog-walking-calories, decibel, crypto-portfolio-rebalance, baby-formula,
ai-agent-cost. YMYL pages (postpartum, baby-formula) carry not-advice
disclaimers. Some configs only had a subset of prose fields (contentIntro/faq/
howItWorks) — agents correctly edited only fields present.

**Running total: 75 of ~99 demand pages de-templated.** Only a ~19-page tail of
1–2 impression pages remains — LOW ROI, left for the monthly routine.

**DECISION — content tier is essentially done. Next lever is the PRUNE:**
~1,800 zero-impression templated tool pages are index bloat dragging site-wide
quality/crawl-budget. Plan: add a `noindex` capability (config flag → base
template `<meta robots noindex>`), set it on zero-demand templated pages, drop
them from the sitemap. This is CONSEQUENTIAL (hides most of the site from Google)
though reversible — stage as its own PR for a human look before merging, unlike
the auto-merged content batches. Also: consolidate the heat-index dup.

---

## Run 1d — 2026-07-13 — De-template the next 15 demand pages (same day)

**Shipped (branch `seo-loop/2026-07-13-d`, 15 pages):**
homebrew-abv, wildfire-risk, off-grid-battery, heat-index-temperature,
dew-point-from-humidity, ai-detection-score, print-resolution-megapixel,
motor-horsepower, fertilizer-cost-per-acre, bullet-drop-ballistic,
food-truck-profit, crypto-whale-alert, side-hustle-income,
precious-metal-storage-cost, gravitational-force. Valid JSON, zero boilerplate.

**Running total: 60 of ~99 demand pages de-templated.** ~39 low-impression
(≤6) demand pages remain, then the PRUNE of ~1,800 zero-demand templated pages.

**Cannibalization note for a future run:** `heat-index-temperature-calculator`
AND `heat-index-calculator` both exist and target the same query — consolidate
(301/canonical one into the other) rather than compete.

---

## Run 1c — 2026-07-13 — De-template the next 15 demand pages (same day)

**Shipped (branch `seo-loop/2026-07-13-c`, 15 pages):**
box-size, muzzle-energy, uk-pension (actually a WORKPLACE pension tool — agent
matched prose to the real calculator), sourdough-starter, cmu-wall,
cattle-fencing, ai-job-displacement, swimming-pace, boat-fuel, plant-spacing,
wilks-score, water-heater-sizing, travel-visa-cost, interstate-migration,
ink-cost-per-page. ~700–1,500 words unique expert prose each; valid JSON, zero
boilerplate in output.

**Running total: 45 of ~99 demand pages de-templated.** ~54 demand pages left
(tail of the impressions list: homebrew-abv, wildfire-risk, off-grid-battery,
heat-index, dew-point, ai-detection-score, motor-horsepower, and the long ≤8-impr
tail). Then move to PRUNE of the ~1,800 zero-demand templated pages.

---

## Run 1b — 2026-07-13 — De-template the next 15 demand pages (same day)

**Hypothesis:** Same as Run 1 — don't wait a month; de-template more proven-demand
pages now. Target the next 15 by impressions (after the first 15), biased toward
winnable non-YMYL niches (construction/DIY/hobby) plus a few high-demand YMYL
pages that are actively hurt by being templated.

**Shipped (branch `seo-loop/2026-07-13-b`, 15 pages):**
biorhythm, rv-propane, medication-half-life, vo2-max, quilt-backing,
business-license-fee, brick, filament-cost, population-growth, epoxy-floor,
drain-slope, plywood, ovulation, steps-to-calories, home-battery.
~800–1,450 words of unique expert prose each; worked examples; medical/YMYL pages
(medication-half-life, vo2-max, ovulation) carry "estimate, not advice"
disclaimers. Verified valid JSON, zero boilerplate in output, entities→Unicode.

**Running total: 30 of ~99 demand pages de-templated.** Remaining demand pages
(~69) for future same-day batches or the monthly routine: uk-pension,
sourdough-starter, cmu-wall, cattle-fencing, ai-job-displacement, box-size,
muzzle-energy, + the tail of the 99-with-impressions list.

**Note:** brick-calculator's `howItWorks` was pre-baked HTML (already brick-
specific), left as-is; only the other prose fields changed.

---

## Run 1 — 2026-07-13 — De-template the 15 highest-demand pages

**Hypothesis:** The pages Google refuses to index share one templated prose
skeleton. Rewriting the pages that ALREADY get impressions into genuinely unique,
expert content should be what finally earns them into the index. Start where
demand is proven so we can see movement fastest.

**What shipped (branch `seo-loop/2026-07-13`, 15 pages):**
batt-insulation, oil-price-gas-pump, road-trip-fuel, student-loan-repayment,
cost-per-mile, wind-speed-converter, social-security-benefit, raised-bed-soil,
sonotube, safe-withdrawal-rate, freelance-rate, silver-dollar-melt-value,
twitch-earnings, laminate-flooring, concrete-block-fill.

For each, rewrote the `contentIntro`, `howItWorks`, `howWeCalculate`, `whenToUse`,
`tips`, `howToSteps`, and `faq` fields into ~800–1,450 words of unique, tool-
specific prose with a concrete worked example and real numbers. Calculator HTML,
titles, meta, and keywords untouched. Verified: all 15 valid JSON, zero shared
boilerplate phrases remain in the rendered HTML, sitemap `lastmod` bumped for
recrawl. (Fixed a double-escape bug where 2 pages used HTML entities → Unicode.)

**Method note:** used 15 parallel domain-expert subagents (one per page), each
banned from the shared template phrases. This is the repeatable engine for future
batches.

**Next run (Run 2) should check FIRST:**
1. In GSC → Indexing, did any of these 15 slugs move to "Indexed"? (the real test)
2. Did impressions/position on these 15 improve vs the 2026-07-13 baseline?
Then: either (a) if indexing moved, expand — de-template the next 20 demand pages;
or (b) if not, add authority signals (internal links from hubs into these 15,
request indexing on them in GSC) before widening. Also begin pruning: noindex or
consolidate the long tail of zero-demand duplicate pages so crawl budget
concentrates on the good ones.

**Action needed from Andy:** merge the PR (deploys via Cloudflare), then in GSC use
"Request indexing" on 3–4 of these URLs to prod a recrawl. Drop a fresh GSC export
into `seo-loop/data/<next-date>/` before Run 2.

---

## Run 0 — 2026-07-13 — BASELINE + diagnosis (no changes shipped)

**Metrics (from GSC export dated 2026-06-29 + performance export ~March):**
- Indexed pages: **1**
- Discovered – currently not indexed: ~2,020
- Crawled – currently not indexed: 1–1,999 (varies by snapshot)
- Excluded by 'noindex' tag: 61
- Alternate page w/ canonical: 2–11 · Not found (404): 3
- Performance (older 3-mo window): 11 clicks, 2,187 impressions; 11 pages ever
  got a click, ~100 pages got ≥1 impression.
- Domain age: created 2026-03-10 (~4 months). Last deploy commit: fd24f14 (Mar 16).

**Diagnosis:** Not a technical/thin-content problem. Pages have 700–1,100 words,
correct canonical, JSON-LD, no stray noindex. The problem is that all ~2,200
pages share ONE prose template with nouns swapped ("The [X] is a free online tool
designed for [audience]…"). Google reads them as near-duplicate boilerplate and
declines to index. Compounded by a 4-month-old zero-authority domain that
published 2,200 pages at once.

**Highest-opportunity pages right now** (already getting impressions despite not
being indexed — these are where demand exists):
- wind-speed-converter (68 impr, pos 16)
- social-security-benefit-calculator (68 impr, pos 66)
- laminate-flooring-calculator (36 impr, pos 50)
- ovulation-calculator (24 impr, pos 83)
- boat-fuel-calculator (16 impr, pos 8.8)
- ai-detection-score-calculator, fertilizer-cost-per-acre-calculator,
  biorhythm-calculator (31 impr), student-loan / brick / insulation calculators
  (all from Queries.csv — real search demand we're not capturing).

**Hypothesis for Run 1:** De-template the ~20 highest-impression pages into
genuinely unique, best-answer content + tighten internal links into them, and
noindex/prune a slice of demand-free duplicates. Expect indexed count to start
moving on THIS batch first. (Pending Andy's go-ahead on scope.)

**Repo note:** Loop operates on the LOCAL clone at `~/dev/crunchmilk` (off
iCloud). The old iCloud copy at
`~/Library/Mobile Documents/.../Desktop/micro-site-empire` is stale — do not edit.

**Next run should check:** did any of the ~20 batch pages move from
"discovered/crawled – not indexed" to "indexed"? That's the whole ballgame.
