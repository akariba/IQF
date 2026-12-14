# CCR Agent | Add and test MPOR scaling and scenario expansion

Work in my existing VS Code session inside the VDI. Carry out this task through testing wherever access and the existing team setup allow. I want to open the **team CCR Agent**, enter a question in the ordinary conversation window and get a clear, accurate analytical answer from either `/mpor-scale` or `/scenario-expansion`. Keep both commands separate. Keep my working local agent available.

**Protect existing work.** Add only the files these two skills need. Do not delete, move, rename, replace, overwrite or clean up any existing shared files or folders. Leave shared data, other skills, colleagues’ sessions and existing defaults unchanged. Preserve all local edits, including work still under review. Do not delete, move or overwrite original local files. Make changes in an isolated candidate. Do not identify the project by a maturity label in chat, documentation or the interface.

## 1. Read the context and verify the locations

Read the two earlier files if available.

- `C:\Users\ak54743\Downloads\CCR-Studio-Reconciliation.md`
- `C:\Users\ak54743\Downloads\CCR-Studio-Reconciliation-v2.md`

Use the first to identify reusable Studio features. Verify them in the actual source before reuse. Use section 6 of the second for the response design. This current instruction supersedes their review-only stopping points, their mode selection and their local-only scope **for the limited team test described here**. Do not execute both old prompts as separate jobs. Do not repeat completed reviews or wait for another session if you can trace the current code yourself. Keep both historical Studio copies read-only. If another agent is editing a file, preserve its work and continue independent checks.

Verify the following locations exactly, using read-only inspection before writing anything on the share.

| Purpose | Exact UNC path | Permission for this task |
|---|---|---|
| Shared project | `\\RUTVNASCTI0653\fs_CCR_Agent\projects\Credit Shocks` | Add only the required team-test files through the supported project mechanism |
| Shared reference data | `\\RUTVNASCTI0653\fs_CCR_Agent\data` | Read only. Inspect only relevant sources |

Check the resolved server, share, existing parent folders and intended project, including any redirection. Do not create a missing root, guess an alternative path, test access by writing a dummy file or follow an unexpected link. If either path cannot be confirmed, withhold affected writes and continue the independent work locally.

Read the team README and relevant launch, configuration and registration code. Trace one working team skill end to end. Establish where skill definitions are discovered, how Python handlers and tool schemas load, where the conversation is rendered and how the team resolves data. Determine whether the team uses a server or a launcher that synchronizes local installations. Check whether adding a folder immediately affects other users.

Before shared writes, post a short progress update with the verified paths, files to add, load mechanism, conflicts and how to return to the current version. Continue without waiting when the change is additive, isolated and reversible within this scope.

## 2. Compare first and preserve both versions

- Identify the actual working local version from the app entry point, imports, skill registry and current changes. Inspect the active `mpor-scale/SKILL.md`, `mpor_scale.py`, scenario skill and calculation modules, data mappings, tests and presentation logic. Inspect the real diff, including uncommitted changes. Preserve unrelated work and keep a recoverable local baseline outside discovery paths.
- Compare each required file, command name, handler name and dependency against the team version. Use relative paths, content differences and SHA-256. Reuse an identical file already available. If a team version differs, retain its features. Never shadow it, create duplicate registrations or silently choose the local copy. Recheck for concurrent changes immediately before any addition.
- Work on an isolated local candidate using the existing project structure. Include only required skill definitions, calculation code, mappings, supported registration and presentation components, focused tests and a short usage note. Keep test files and notes outside runtime discovery unless the framework specifies otherwise.
- Exclude personal settings, credentials, conversation history, caches, virtual environments, old Studio application files, unrelated data, launcher fixes and generated workbooks. Do not change `analysis_scripts.py`, bypass existing checks, introduce a database, install global packages, mirror directories, reset Git, force a merge, change access rights or restart shared services.

## 3. Resolve the data in the team context

Trace the working local sources from `@data/ts`. Compare the exact local inputs with the relevant team snapshots. Check the MPOR workbook `20251205 MPOR Scalar Summary V8.xlsx`, the distinct GSST deflationary and inflationary FY and 10D files, the reconciliation workbook `Scaled shocks.xlsx` and only the methodology or mapping files actually required.

Use the supported project-specific resolver and existing permitted team sources. Record the selected filenames, SHA-256, versions, scenario family, horizon and logical paths. Verify that the team runtime can read them **without** my personal connector, Downloads directory, credentials or a change to the global data root. A matching filename alone is insufficient.

If a required snapshot differs or is missing, preserve all versions. Add a separate, clearly identified snapshot only when its use is allowed for the team audience and the existing project mechanism supports a versioned reference under Credit Shocks. Otherwise report the missing reference and keep unaffected operations available. Never run workbook macros, refresh external links, resave sources or substitute a different release silently.

## 4. Improve the answers inside the existing conversation

Keep the main CCR Agent’s light-blue theme, white background, fonts, navigation, composer, sources and copy controls. Limit presentation changes to these two skills. Use native components and existing theme colours. Use a scoped result template or extension when available. Never change global styling or create a separate interface.

**Show the answer first.** Give the factor, scenario, direction, horizon and units as applicable. Highlight one leading value and at most two helpful comparisons on a pale blue background. Add one sentence explaining what matters. Keep important limitations visible. Put calculation steps, workbook cells, model sections, full precision and source versions in the existing details or Sources area. Avoid private paths, process narration and repeated summaries.

| Question | Preferred response |
|---|---|
| MPOR lookup | A single scalar as a percentage with the raw multiplier and source cell. No invented shock or unnecessary chart. |
| Horizon conversion | Signed target shock, input and scalar ratio. Show two labelled bars on a common zero-based scale when useful. Keep curve tenor separate from shock horizon. Show both scalar cells and the substitution. |
| One expanded factor | Show original driver → evidenced rule → derived FY shock → target factor’s scalar → 10D result → workbook comparison. Mark prescribed, derived, scaled and reference values clearly. |
| Reconciliation | Lead with the count actually compared and the main exception. Show matched, precision-only, discrepant, missing and excluded separately. For comparable rows show calculated value, reference, signed difference, unit and reason. Offer access to all exceptions even if only the first 30 appear initially. |
| Missing inputs | Say which factor, driver, mapping or parameter is missing and which calculation it blocks. Keep valid partial results available. Never substitute zero. |

Use navy text, light-blue headers, blue and teal for comparisons and amber for exceptions. Use explicit labels alongside colour. Negative shocks are valid values. Use green only for a stated check that passed. Right-align numbers, preserve signs and distinguish percentages, percentage points and bp. For comparable differences use bars centred on zero. Separate unlike units, horizons and scenario families.

Charts, tables, copy text and follow-ups must use the same structured result. Use existing chart support only. If the team interface accepts only Markdown, implement a clean compact Markdown answer and report the limitation. Never inject executable content into chat. Do not copy the example HTML or hardcode any example data. Check narrow widths, sidebar open, keyboard access, copied text, streaming and reopening a conversation. A response should appear once.

## 5. Preserve the mathematics and explain exceptions

Use the existing deterministic handlers. Preserve `target_shock = input_shock × target_scalar / source_scalar` with compatible reference bases. Keep the actual source horizon, direction, FX quotation, units, precision and exercise-specific rules. Validate the denominator. Round only for display. Do not infer input shocks from outputs, double-scale a 10D result or assume a full-year basis without evidence.

Keep scenario targets and expected workbook results out of driver inputs. Derive first and compare afterward. Preserve documented execution order. Distinguish an executable mapping from an implemented regression, PCA or credit model. If required parameters are unavailable, name the gap. Do not invent coefficients, fit to reference outputs or change methodology to improve apparent agreement.

The last local report showed these counts for the FY-to-10D comparison. Use them only as a cross-check for the same source versions.

| Scenario | Matched | Precision only | Discrepant | Missing | Excluded | Compared | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| Deflationary | 261 | 28 | 78 | 231 | 404 | 367 | 1,002 |
| Inflationary | 310 | 57 | 0 | 231 | 404 | 367 | 1,002 |

For these counts, compared = matched + precision only + discrepant. Keep precision-only differences visible at full precision. Use the existing precision rule and report any missing tolerance without inventing one. Report actual results for the selected snapshots and explain changes. Never report that 1,002 rows matched. Keep the 78 IR discrepancies visible if reproduced. If supported, show a compact comparison of the two scenario families using equal scales and labelled counts. Keep coverage separate from the comparison results. The alternative IR table is a hypothesis for review. Do not automatically switch tables. Preserve the CNH/CNY discrepancy, missing scalars and any uncertainty over the workbook release.

## 6. Place only the verified additions and test the team agent

1. Run focused local calculation and rendering checks before adding anything to the team project. Compare numerical outputs before and after the presentation work. Collect any pending test result. The previous report mentioned 41 focused tests passing, a broader run pending and four environment-related exclusions. Give current pass, failure, skip and exclusion counts separately.
2. Prefer the existing project-scoped test version or per-session selection. If both skills are already correctly available in the team version, test them in place. Otherwise prepare the complete candidate outside any watched folder. Check the exact file list and hashes. Use the supported additive mechanism under the verified project. Avoid exposing half-written files, backup copies or competing registrations. Verify the destination hashes. Repeating this task must not create duplicates.
3. Make the candidate available in my team session using the supported refresh or launcher. Keep the previous selection available. If project discovery would immediately change other users’ active versions, use an existing opt-in test route. If there is none, keep the candidate outside discovery and report the constraint. If a shared file must be edited in place, an existing command displaced, a global change made or another location written to, leave that operation untouched. Prepare the minimal proposed diff locally, name the exact file and describe the required owner action. Continue all safe tests. Do not leave an incomplete candidate in a watched location.
4. Open a fresh conversation in the team agent or its official synchronized installation. Identify its build, selected project/version, loaded skill and handler paths, and resolved input hashes. For a synchronized installation, verify the loaded files against the shared candidate and rule out personal overrides. A local development session, a copied folder, an endpoint health check or a direct Python call alone cannot establish team execution.
5. Verify the syntax against the loaded skill help. Run the following in ordinary team chat, one request at a time. Use fresh conversations for independent checks. Record actual requests and results. Never pass the expected result to a tool as an input.

| Request | What to verify |
|---|---|
| `/mpor-scale summary` | Visible coverage, horizons and selected reference version |
| `/mpor-scale equity Germany down 10D` | Scalar only. For the previously tested V8 workbook check `Equity Scalars Doc!H17`, raw 0.336888286454383 and display 33.69% |
| `/mpor-scale equity Germany down 10D -40%` | Hypothetical annual input, only if the confirmed syntax uses an annual basis. Prior result approximately −13.48% |
| Original explicit 20D-to-10D request | Retrieve the exact request from local test evidence. Check that `source_horizon=20D` reaches the handler, with both cells, ratio and bp. If unrecoverable, say so and run a separately labelled hypothetical AUD 1Y rate shock of −60 bp from 20D to 10D |
| `/mpor-scale reconcile Defl IR row 19` | Inspect actual source values, both scalar cells and any precision or mapping difference |
| `/scenario-expansion summary` | Available families, executable methods and blocked models |
| `/scenario-expansion expand deflationary` | Independently derive DKK from the EUR driver before reading the reference target |
| `/scenario-expansion reconcile deflationary` | Verify comparison counts, DKK and at least one actual IR discrepancy when present |
| `/scenario-expansion reconcile inflationary` | Verify independent inflationary results, exclusions and missing rows |
| “How did you calculate the Danish krone shock in the deflationary scenario? Show the source cells and check the 10-day result.” | Natural-language routing, calculation trace and a readable answer in the team conversation |

For the previously reported deflationary inputs, the DKK check was `−0.18 × 0.291554221 = −0.05247975978`, displayed as −5.25%. Verify the actual rule, cell addresses and scalar version independently. Also check that “downward” works on the first attempt for Germany equity. Test one unsupported input and one harmless unrelated skill. Confirm that existing shared files, raw data and previous versions remain intact. If the chat UI is inaccessible, run the supported team dispatcher checks and mark the visual check pending.

## 7. Finish with a short answer I can use immediately

Start with **where I can open the team agent**, which project or version to select, any refresh needed and **two exact commands that you actually tested**, one per skill. If either command is unverified, label it accordingly.

Then give a compact table per skill covering files placed or reused, registration confirmed, team handler executed, result reconciled and answer viewed in chat. Mark each independently. Include actual paths, selected workbook and SHA-256, numerical results, test status, unresolved issues and any next action. Give one reversible way to switch back using the existing selector or launcher without deleting files. If blocked, state exactly where and provide the complete local candidate location. Do not describe a locally prepared candidate as available to colleagues.

Begin with the read-only inspection. Proceed through every safe step in this instruction.
