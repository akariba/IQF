# CCR Agent | Reconcile Studio and improve analytical answers

## Purpose

An analyst should be able to read a shock, see its horizon and units, understand the most important exception and trace the result to evidence inside the existing CCR conversation. Keep the main agent’s light-blue theme, white background, navigation, message controls, fonts and chat width. Borrow the useful analytical interactions from Shock Calibration Studio. Leave the main application design intact.

This file replaces the earlier reconciliation instructions for this task. It contains two separate instructions. Follow the mode in my VS Code message. State the active mode on one line when you start.

| Mode | Who runs it | Work and stopping point |
|---|---|---|
| **REVIEW** (default) | A separate session while calculation work continues | Read sections 1–7. Compare both Studio copies with the current CCR agent, including how answers are displayed. Return findings and a short handoff in chat. Stop without editing anything. |
| **APPLY** | The session working on the local CCR agent, after the current calculation work is stable | Use the review handoff if supplied. Recheck the live rendering path and any files that changed. Follow sections 1, 5, 6 and 8. Implement and test only the presentation changes in the local CCR agent. The Studio projects remain read-only. |

When no mode is given, run REVIEW only. Never proceed from REVIEW to APPLY on your own. If an earlier review is complete, inspect only missing evidence and changed files. If the handoff is absent in APPLY mode, trace the rendering path yourself and continue using native CCR components. The old project is a source of ideas and evidence. It is never a runtime dependency.

The optional companion `CCR-Answer-Styles.html` illustrates four response layouts using static example values. It is a visual reference only. The selector, example labels and frame belong to the reference document. Do not copy them into the chat or use example data as live output. The requirements below are sufficient without that file.

## 1. Identify the three projects

Use these paths from the earlier project-location check.

- Studio A — `C:\Users\ak54743\Downloads\Shock Calibration`
- Studio B — `C:\Users\ak54743\Downloads\OneDrive_2026-12-07\Shock Calibration`
- Current target — resolve the actual local CCR agent under `C:\Users\ak54743\Downloads\CheifOfAgents` through the active workspace, application entry point, skill registry and handler imports. Confirm the real directory spelling. Locate `/mpor-scale`, `/scenario-expansion` if present, the connector resolving `@data/ts`, and the actual frontend or message renderer used in Conversation. Verify where the active local agent loads each part.
- Current design brief — `C:\Users\ak54743\Downloads\CCR-Shock-Calibration-VSCode-Prompt.md`. Read it for intended scope only. Distinguish requirements from code actually present.

Confirm all paths before comparing. The open workspace was previously identified as Studio B. Do not assume it is the better copy. Ignore unrelated notebooks, including any notebook cell attached to this chat. If a location is inaccessible, name it and continue with the accessible evidence. Work only in the local VDI. Keep credentials, client data, unrelated files, user history and personal configuration outside the comparison. Never edit the original workbooks, resave them, enable macros, move raw files, change global data roots or write to the team share.

**In REVIEW mode** another VS Code session may be implementing the CCR changes. Do not interrupt it, switch branches, start or restart servers, install packages, run migrations, change test settings globally, refresh market data or call external services. Do not move or deduplicate project folders. Leave the 21 active source files, archives, existing reports and team share untouched.

## 2. Compare Studio A with Studio B first · REVIEW

1. Read the README, project instructions, entry points, dependency files, backend, frontend, tests, relevant documentation, configuration schemas and any local Git history available without a fetch. Inspect uncommitted changes as well as recorded revisions.
2. Compare meaningful files by relative path and SHA-256. Separate identical, A-only, B-only and changed files. For changed modules inspect the functional differences. Exclude environments, dependency folders, caches, build outputs, credentials and logs. Compare data inventories separately without copying market data.
3. Identify the copy matching the old chatbot screenshot. Search for visible labels such as “Ask the evidence layer”, “Analytical view”, “Import & Validate” and “Scenario Manager”. Find the chart series, table rows, details panels, filters, tooltips and follow-up handlers behind these labels. Match labels to actual frontend routes and backend calls. Both copies may match the screenshot.
4. Recommend a preferred source **per component** with the reason. One copy may have better calculations while the other contains later tests or mappings. A folder date or modification time alone is insufficient. If the copies are equivalent, say so and avoid duplicate analysis.

## 3. Establish what each feature really does · REVIEW

For each promising capability trace a request from the user interface or chat through routing, function call, source data, deterministic calculation, validation and final response. Record the exact relative file path, function or class, relevant lines, test and dependencies. Separate working code from documentation, static screenshots, demonstration fixtures, cached results and unused functions.

Inspect these candidates in priority order.

| Capability | Evidence to look for | Possible destination |
|---|---|---|
| Risk-factor search and mapping | Search by country, currency, instrument, ticker, curve and tenor. Check aliases, multiple matches, factor IDs, derived relationships and unmapped cases. | Shared factor resolver for both current skills |
| Scenario Manager | Workbook parsing, row keys, multiple tenors, shift type, original vs calculated shock, variance and exception handling | Scenario expansion and MPOR reconciliation |
| Source trace and explanations | File, cell, series ID, observation window, formula, run ID and follow-up questions such as “why this number?” | Both current skills |
| Units and direction | FX quote inversion, appreciation versus depreciation, bp, percent, volatility points, absolute vs relative changes and direction aliases | Shared validation and MPOR request parsing |
| Scenario expansion | Actual driver lists, model parameters, regression, principal component reconstruction, credit bucket rules, overrides and exclusions | Scenario expansion only when the relevant method and parameters are evidenced |
| Data discovery and quality | Olympus HDS queries, local catalogue search, approved extracts, coverage dates, missing observations, duplicates, frequency and calendar checks | Reusable quality checks now, historical data access later |
| Historical analytics | Rolling changes, percentile rank, quantile, worst move, exceedances, VaR and expected shortfall. Trace the implemented maths and tests. | Future historical shock calibration |
| Analyst experience | Search results, chart data, distribution markers, displayed observations, follow-up context, export and independent review | Reuse the smallest useful result structure or interaction supported by the CCR agent |

Report which of these are actually present. Use the existing architecture as the constraint. Do not propose importing the Studio frontend, its server, its separate chat agent or its storage stack just to reuse a calculation. If old code depends on DuckDB, Parquet, a web framework or an external model, explain what can be separated and what would remain dependent. Do not create a new database or data pipeline.

## 4. Trace real examples and check for misleading matches · REVIEW

Use existing local evidence. Run only demonstrably isolated, offline checks that leave source files and running services unchanged. If a test writes data, requires credentials, starts a service or has unclear effects, inspect its source and mark it unexecuted. Never present code inspection as a successful run.

### A. Reproduce the old search experience

The old screenshot appears to show a request to find gold, silver, platinum or palladium history, followed by coverage and a quantitative result. Trace one such request. Identify whether the result comes from a dynamic HDS request, an existing local extract, a catalogue entry or fixed demo data. Show whether the chart, observation table and text answer share the same source and calculation. Check whether a follow-up reliably retains the selected factor and changes only the requested horizon.

### B. Historical example

Look for the earlier JPY/USD example, possible HDS identifier 2107899 and the question “Where does a 10% JPY appreciation rank over 10 business days since 2007?” Verify the mapping, quote, date filter, business-day treatment, sample size and rank formula. A prior discussion reported 5,175 levels and 5,165 ten-step moves. Treat these as leads only. Explain any discrepancies. Check that the code cannot substitute spot history for FX volatility.

### C. Current MPOR baseline

Trace the active CCR tool and compare it with any older horizon logic. The prior Germany downward scalar-only lookup used `Equity Scalars Doc!H17` in the V8 reference. The recorded raw multiplier was 0.336888286454383. Check whether the older project contributes better factor resolution, first-call recognition of “downward”, units, explanations or independent tests.

Historical rolling movements and ERM scalar conversion answer different questions. Do not treat an old time-series routine as a replacement for the existing conversion rule. For one comparable source and target basis the current rule is `target_shock = source_shock × target_scalar / source_scalar`. Check for double scaling and confusion between instrument tenor and shock horizon.

### D. Scenario expansion

Trace a single old Scenario Manager row from its source to the displayed result. Determine whether Studio merely reads or compares a stored shock, independently calculates a historical candidate, or predicts a new target from drivers. Label each operation accurately.

Compare any real expansion logic with the current scope of 231714 multiple linear regression, 233441 PCA term structure and both 237546 credit documents. Identify the model version, driver keys, parameter source, units, tenor alignment, override handling and order of scaling versus expansion. A regression library import, a row mapping or a matching output alone cannot establish model equivalence.

If available, identify a candidate test where the prediction can be computed without reading the reference target. If evidence is insufficient, name the exact missing mapping, coefficient set, score, loading or rule. Do not invent parameters or fit a model during this review.

## 5. Reconcile with the current build

Compare the legacy findings with the current local implementation of `/mpor-scale`, any scenario-expansion work in progress, and the intended later historical skill. Inspect both the command definition and the actual handler. Treat the current brief as intent. Label features implemented, registered, tested or proposed separately.

Record the target revision or hashes of the relevant source files at the start and end. If another agent changes a file, recheck only the affected comparison or mark it provisional. Never revert its work. In APPLY mode, isolate your own edits and preserve pending changes. If another session is editing the same files, keep those files read-only, finish independent checks and report the collision.

For each candidate, identify the smallest reusable unit, its inputs, outputs, dependencies, known limitations, the target integration point and one test that could justify adoption. If the current implementation is already stronger, keep it and identify only missing tests or usability improvements.

## 6. How analytical answers should read

### 6.1 Inspect the existing response path

Start with one ordinary CCR conversation. Trace the command or natural-language request through the registered skill, Python result, message serialization, streaming, conversation history and on-screen answer. Name the files and functions. Check whether the UI receives structured results or only Markdown. Identify where the same information is currently repeated by the model, tool and renderer.

Check the active theme variables, table renderer, existing chart components, expandable details, sources, copy action, accessibility and responsive behaviour. In REVIEW, identify what can be done in a skill template, what needs a small local renderer change and what is unavailable. In APPLY, use the smallest supported solution.

Compare Studio’s compact analytical view with the CCR answer. Identify precisely how each chart point and table row is linked to its factor, window and result. Keep the strongest interaction that works inside a single answer. Do not import the old application shell, dark colours, navigation, separate right panel, server, storage or global CSS.

### 6.2 Read the answer in this order

1. **Subject.** Name the instrument or scenario and what was measured. Use a short context line with direction, actual horizon, as-of date, window, confidence or units only when relevant.
2. **Answer.** Give the requested number first, including its sign and unit. Add at most two helpful comparisons in one pale blue strip. One number gets one compact line. A blocked request explains the missing input in place of the number.
3. **Interpretation.** Use one plain sentence supported by returned data. Explain the largest difference, concentration or meaning of a scalar. Avoid speculative explanations, repeated headings, process narration and decorative badges.
4. **Comparison.** Use one chart when it helps answer the question. Prefer a single table with aligned bars and exact labels over repeating the same data in multiple blocks. Use a proper text table if needed. Preserve order and ties.
5. **Material limitations.** Place exceptions affecting interpretation beside the result. A missing input, overlapping windows, unresolved mapping or missing tolerance must remain visible with details closed.
6. **Evidence.** Show a short source label near the answer. Put the full calculation, precision, mapping, data version, exclusions, reference cells, run evidence and methodology in existing expandable details or the existing Sources area. Preserve access to the evidence when copying or reopening a message. Show logical dataset names or workbook names, sheet and cell. Hide personal Windows paths and debug chatter.

Use at most one context-aware follow-up when useful and supported, such as “Show the 5Y calculation”. Honour the selected factor, quote, units, scenario, horizon and source version. Change only what the user asks to change. Reuse an existing interaction for follow-ups. Never show a button that does nothing.

### 6.3 Colour and layout

Use the main CCR design tokens first. These are visual targets for the light theme if a token is missing.

| Element | Visual treatment |
|---|---|
| Surface | White with fine blue-grey rules `#D6E5F3`. Use pale blue `#EEF7FF` for the summary and table headers. Remove heavy black header bands only inside these answers. |
| Typography | Existing interface font. Navy `#102D4C` for text and `#445F78` for context. Use the existing heading scale, 14–16 px body text and a 24–32 px leading value when space permits. |
| Comparisons | Deep blue `#1257AE` for the main number, medium blue `#367BDA` for the first series, teal `#09857F` for a second category. Pair every colour with text, a sign or a distinct mark. |
| Exceptions | Amber text `#77470B` on `#FFF8E9` for caveats and unresolved cases. Reserve red for an actual error or a confirmed breach. Reserve green confirmation for a check that ran and passed its stated rule. A negative move can be a valid result. |
| Tables and charts | Right-align values with tabular digits, align units, use readable dates and thin separators. Keep one zero line and a labelled scale for signed bars. No gradients, pie charts, gauges, 3D effects or decorative sparklines. |

Respect the existing dark-mode switch if present without changing its defaults. On narrow screens, stack key figures, remove optional chart decoration first and keep signed numbers and units legible. Never let a table widen the page or cover the composer. Support keyboard navigation, visible focus, sufficient contrast, visible numeric labels and a text alternative for every chart. Use built-in theme styles wherever possible.

### 6.4 Match the output to the task

**MPOR scalar lookup.** A single scalar needs a value, a precise label and its source. No chart. Example from an earlier local run, for layout only:

> **Germany · Equity · Downward · 10D**  
> **33.69% of the annual reference**  
> Multiplier 0.336888286454383. No shock was applied.  
> MPOR Scalar Summary V8 · Equity Scalars Doc!H17

Keep the workbook column label, header H3, actual precision, release and source details available. Never show a scalar as a signed equity return. Never apply a shock when the user requested only a lookup.

**MPOR conversion.** Lead with the signed target shock and unit. Show the source shock and the unrounded scalar ratio with display rounding. Keep curve tenor separate from both horizons. Use two labelled bars on a common signed axis only if the comparison helps. Never plot the dimensionless scalar on the shock axis. In details show both scalar cells, direction, unit, source horizon provenance and the substitution into the existing formula.

A separate formatting test uses a hypothetical AUD 1Y rate shock of −60 bp at 20D, with illustrative inputs 0.354106458 and 0.294583186. The example yields about −49.91 bp at 10D. Keep this labelled as a test if used. Do not infer the original user input, assume the mapping, or hardcode any values from this file. A zero input is distinct from a missing shock and cannot establish the validity of the scalar selection.

**Scenario expansion.** For one target show the scenario, driver inputs, mapping or model, parameter source, intermediate arithmetic, result, unit and horizon. Give the analyst a direct route to “How was this calculated?” Show whether the result was prescribed, derived, scaled or merely read from a workbook. Preserve overrides. A source lookup must not masquerade as an independently calculated prediction.

For several rows lead with the comparison count, exceptions and most material difference within each compatible unit group. Use a compact table.

| Factor or tenor | Calculated | Reference | Difference | Status |
|---|---:|---:|---:|---|
| 5Y | −38.00 bp | −37.60 bp | −0.40 bp | Differs |
| 30Y | — | −18.00 bp | — | Missing driver |

These two rows are synthetic layout examples. Define signed difference as calculated minus reference and verify the backend convention. Label the actual convention if it differs. Use zero-centred bars beside comparable rows, never across mixed units, horizons or scenario families. Show a zero as zero and unavailable as an em dash with a reason. Keep blocked or excluded rows visible in coverage counts. Where no tolerance is supplied show the raw difference and indicate that acceptance is pending. A rounded zero must not hide a small difference. Do not claim a match from rounding. Keep a held-out workbook value separate from prediction inputs. Preserve the independence of the calculation even when sorting or expanding the table.

**Historical analysis already available in CCR.** Use the same visual treatment only when an existing result provides the necessary numbers. No new historical calculation, storage layer or data retrieval is requested. The user’s screenshot reported FTSE 100 (UKX), 10-day downside, 99% confidence, 1 Jan 1997 through 6 Nov 2026, 7,542 overlapping returns and the 75 worst observations. Its signed values were −13.29% expected shortfall, −9.32% VaR cutoff and −25.46% worst move ending 18 Mar 2020. These are screenshot values, not independently verified benchmarks.

- The ten visible rows support a ranked chart of signed returns by window end date. Seven end in March 2020 and three in October 2008. Keep the overlap warning visible. Do not extend that concentration claim to all 75 observations.
- Use actual dates and a zero baseline. Use the source date cutoff instead of “present”. A histogram requires the full eligible return sample or verified bin counts. A historical line requires a real time series. Never fabricate a series from summary statistics.
- Keep the data coverage dates separate from the selected analysis window. Check the actual return formula. The screenshot shows `P(t) / P(t−10) − 1`, which is a simple return. Verify the implementation before labelling a method. Do not repeat the ambiguous phrase “log-simple”. Preserve the actual sample rule, quantile definition and tail convention where known. Flag a method discrepancy without changing the engine.
- “Break this down further” should retain the original factor, period, sign, horizon and measure. A period breakdown of expected shortfall must show actual period results when available. Counts alone describe coverage. Do not imply that a count-only table answers the risk question. Keep the original aggregate separate from any new period statistics.

### 6.5 How to render and verify

- Use one authoritative calculation result for the answer, chart, labels, table, details and copy text. Preserve full-precision values internally. Round at display time only. Never reconstruct a calculation from rounded prose, scrape the answer for numbers or ask a model to generate chart points.
- Use existing structured messages and approved chart components where available. Prefer small scoped changes that leave unrelated agents and messages untouched. If rich content is unsupported, use clear native Markdown with the number first, a narrow table, one caveat and a compact source line. Do not inject CSS, raw HTML, executable markup, scripts or untrusted chart specifications through model text. No external network calls, new chart dependencies or web embeds.
- On streamed replies, present the final analytical block once when data are complete. Keep ordinary text, existing sources, copy, accessibility and message history functional. Prevent stale charts if a request is cancelled, retried or followed by a different factor. Unknown or incomplete data must fall back safely.
- If the local UI is read-only, use the supported result template path and report which visual controls remain unavailable. If only a design is possible, say so plainly. Never describe a screenshot, direct Python call or health check as proof of a rendered agent response.

## 7. REVIEW output · return one decision in chat

Lead with three findings. Which Studio copy is the best source for each important module? What is worth reusing immediately? What would be risky or redundant to import?

Then provide the following.

1. **Copy comparison** — actual paths, revisions or hashes, counts of identical, changed and unique source files, and material differences.
2. **Feature reconciliation** — a compact table with capability, A/B source path and symbol, current CCR equivalent, evidence level, reuse decision, dependency and priority. Use “executed locally”, “code traced”, “test present but unrun”, “UI or document only” or “not found” as appropriate.
3. **Request traces** — for the four examples above, show actual source, calculation and output evidence or the precise gap. Keep raw market data, private configuration and credentials out of the report.
4. **Ranked shortlist** — recommend at most five improvements. For each, give analyst benefit, proposed source and destination, adaptation needed, effort, main risk and an acceptance test. Choose among reuse, adapt, keep current, defer and exclude.
5. **First implementation proposal** — choose one small improvement with the strongest evidence and lowest dependency burden. Give the exact source functions, target files, expected behaviour and regression checks. Identify which parts of the existing implementation must remain unchanged.
6. **Integrity check** — state what you inspected, what you actually executed, what you could not verify and whether you changed any files or services.
7. **Presentation handoff** — give the active message path and symbols, existing light-blue theme tokens, chart support, current limitations, the smallest proposed edits and the exact tests. Include one compact before/after answer for MPOR and one for scenario expansion. Label all example values. Include a short text block I can paste into the active local CCR session for APPLY mode.

**End REVIEW here.** Leave all applications, data and services untouched. Sections below are instructions solely for the local implementation session when I specify APPLY.

## 8. APPLY only · integrate the presentation into the local conversation

Finish the current calculation tests first. Preserve their results and any existing local edits. Record the pre-change behaviour of the two commands. Work in the existing local CCR agent. Retain all current calculation handlers, registration, data sources and tests. Do not port unrelated Studio features. This task changes how analysts read the result. It does not authorise changing the mathematical methods, source mappings, formulas, data roots or approval logic.

1. Trace the live message path as in 6.1. Use the review notes when available. Implement the supported layouts in 6.2–6.5 for `/mpor-scale` and `/scenario-expansion` through normal conversation and slash-command routing. If the existing historical response already exposes data in the same supported structure, reuse the layout there as well. If it does not, explain the gap and leave its calculations intact.
2. Keep styling local to these results. Retain native interactions, sources and existing fallbacks. If a method is blocked, show the reason clearly and preserve any independently available evidence. Never fabricate a result to fill a card.
3. Run focused presentation and regression tests in the intended environment. Compare original and post-change numeric outputs, field by field, including signs, units, precision, scalar cells, difference convention, exclusions and evidence. Verify that displaying a result does not trigger a second numerical run. Report exactly what passed, failed or was blocked.
4. Verify actual rendered local chat answers at desktop width and with the history sidebar open at a narrow width. Use the normal local refresh mechanism if needed. Do not interrupt another user. If browser access is unavailable, state which UI checks are still unverified.

| Check | Expected behaviour |
|---|---|
| Germany equity, downward, 10D scalar only | One multiplier and source, no invented shock, no chart and no false reconciliation label |
| Explicit 20D → 10D conversion | Correct signed shock, ratio, both source cells, units and optional two-bar comparison. Verify zero and absent shock separately |
| One scenario target | Confirm driver, parameter, result and reference roles. If inputs are missing, render the precise blocker |
| Multiple tenors | Show exact, differing, missing and tiny non-zero differences. Keep unlike units apart. A chart and table must agree row by row |
| Existing history, if supported | Verify chart labels against actual returned observations, correct window cutoff, and visible overlap caveat |
| Follow-up, copy and reopen | Same values and source links after streaming, navigation, copy and history reload. One answer per request. No stale factor or duplicated summary |
| Safety and accessibility | Long names, text resembling markup, missing fields, keyboard use, narrow width, existing dark mode, chart unavailable and one unrelated conversation |

Return a concise chat response with the changed files, what is visible through the local agent, any remaining fallback, which tests actually ran and three exact requests that I can enter in the normal CCR chat. Show one real example per current skill if supported. Distinguish a numeric check, a rendered reply and a match to a reference. Leave shared files untouched. Do not create a separate interface, demonstration, report, database or extra skill.
