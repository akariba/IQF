# Reconcile Shock Calibration Studio with the current CCR agent

## Assignment and stopping point

Run a read-only technical and quantitative comparison. We built a standalone Shock Calibration Studio last month. We are now improving the existing CCR agent. Identify which earlier capabilities will materially improve our current skills, which already exist in the target, and which belong in a later phase.

The business goal is to let an analyst select a risk factor, understand the evidence behind a shock, apply the right horizon conversion and trace how driver shocks generate additional scenario rows. Find reusable functions, tests, mapping rules and analyst interactions. Do not migrate the entire application.

**This is an assessment only.** Do not edit either Studio copy or the CCR agent. Do not implement the previous build prompt in this session. Deliver the findings in the VS Code chat and stop.

## 1. Identify the three projects

Use these paths from the earlier project-location check.

- Studio A — `C:\Users\ak54743\Downloads\Shock Calibration`
- Studio B — `C:\Users\ak54743\Downloads\OneDrive_2026-12-07\Shock Calibration`
- Current target — resolve the actual local CCR agent under `C:\Users\ak54743\Downloads\CheifOfAgents` through the active workspace, application entry point, skill registry and handler imports. Confirm the real directory spelling. The target uses the existing `/mpor-scale` command and a connector resolving `@data/ts`.
- Current design brief — `C:\Users\ak54743\Downloads\CCR-Shock-Calibration-VSCode-Prompt.md`. Read it for intended scope only. Distinguish requirements from code actually present.

Confirm all paths before comparing. The open workspace was previously identified as Studio B. Do not assume it is the better copy. Ignore unrelated notebooks, including any notebook cell attached to this chat. If a location is inaccessible, name it and continue with the accessible evidence.

Another VS Code session may be implementing the CCR changes. Do not interrupt it, switch branches, start or restart servers, install packages, run migrations, change test settings globally, refresh market data or call external services. Do not move or deduplicate project folders. Leave the 21 active source files, archives, existing reports and team share untouched.

## 2. Compare Studio A with Studio B first

1. Read the README, project instructions, entry points, dependency files, backend, frontend, tests, relevant documentation, configuration schemas and any local Git history available without a fetch. Inspect uncommitted changes as well as recorded revisions.
2. Compare meaningful files by relative path and SHA-256. Separate identical, A-only, B-only and changed files. For changed modules inspect the functional differences. Exclude environments, dependency folders, caches, build outputs, credentials and logs. Compare data inventories separately without copying market data.
3. Identify the copy matching the old chatbot screenshot. Search for visible labels such as “Ask the evidence layer”, “Analytical view”, “Import & Validate” and “Scenario Manager”. Match labels to actual frontend routes and backend calls. Both copies may match the screenshot.
4. Recommend a preferred source **per component** with the reason. One copy may have better calculations while the other contains later tests or mappings. A folder date or modification time alone is insufficient. If the copies are equivalent, say so and avoid duplicate analysis.

## 3. Establish what each feature really does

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

## 4. Trace real examples and check for misleading matches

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

Record the target revision or hashes of the relevant source files at the start and end. If another agent changes a file, recheck only the affected comparison or mark it provisional. Never revert its work.

For each candidate, identify the smallest reusable unit, its inputs, outputs, dependencies, known limitations, the target integration point and one test that could justify adoption. If the current implementation is already stronger, keep it and identify only missing tests or usability improvements.

## 6. Return one decision-ready answer in chat

Lead with three findings. Which Studio copy is the best source for each important module? What is worth reusing immediately? What would be risky or redundant to import?

Then provide the following.

1. **Copy comparison** — actual paths, revisions or hashes, counts of identical, changed and unique source files, and material differences.
2. **Feature reconciliation** — a compact table with capability, A/B source path and symbol, current CCR equivalent, evidence level, reuse decision, dependency and priority. Use “executed locally”, “code traced”, “test present but unrun”, “UI or document only” or “not found” as appropriate.
3. **Request traces** — for the four examples above, show actual source, calculation and output evidence or the precise gap. Keep raw market data, private configuration and credentials out of the report.
4. **Ranked shortlist** — recommend at most five improvements. For each, give analyst benefit, proposed source and destination, adaptation needed, effort, main risk and an acceptance test. Choose among reuse, adapt, keep current, defer and exclude.
5. **First implementation proposal** — choose one small improvement with the strongest evidence and lowest dependency burden. Give the exact source functions, target files, expected behaviour and regression checks. Identify which parts of the existing implementation must remain unchanged.
6. **Integrity check** — state what you inspected, what you actually executed, what you could not verify and whether you changed any files or services.

Stop after this comparison. No copying, merging, rewriting, deployment, data cleanup or new skill creation in this pass.
