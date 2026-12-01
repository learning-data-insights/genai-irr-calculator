# Changelog

## 2026-11-30 — LDI branding, on-screen instructions, and coding sheet template links

This release adds Learning Data Insights branding, replaces the empty-state message with instructions for using the tool, and links to the coding sheet templates. No calculation, parsing, or export logic changed, and the script is untouched.

### Added
- **LDI branding.** The white LDI circle sits at the right of the header, and the full Learning Data Insights mark sits at the left of the footer. Both link to https://www.learningdatainsights.com and open in a new tab. The footer mark is vector artwork (Karma Medium at 26 pt, 24 pt line spacing, tracking 50 for "Learning" and 25 for "Data Insights", color #275D83, text converted to outlines) embedded in the file, so it stays sharp at any size and the tool is still a single file.
- **Instructions on the main screen.** The "No results yet" message is replaced by a "How to use this calculator" card with five steps (upload, check the sheet version, set the columns, filter coders, calculate), the score band cutoffs, and a pointer to the ℹ methodology note on the results screen. The card shows until results are calculated.
- **Links to the coding sheet templates.** The instructions card links to the Automated Scoring, Item Generation, and Formative Feedback templates and to the docs folder in the GenAI Evidence Hub repository, where the templates are kept. A shorter link to the folder sits under the upload box and stays visible after results appear.

### Changed
- **The page layout no longer depends on fixed header and footer heights.** The area between the header and footer previously used a hard-coded height, so adding the logos would have clipped it. It now fills the remaining space, and the footer text wraps beside the logo on narrow windows.
- **README revised** to match the white paper: it now describes the tool as an adaptation of Krippendorff's alpha that does not correct for chance, lists the external resources the page loads, documents the row-skipping rules and the identity columns used for metric realignment by domain, notes that Other / Custom has been tested only on synthetic data, and adds license and feedback information. Redundant passages were merged.

## 2026-11-10 — Visual identity matched to triageQ, light theme, and color-independent score bands

This release restyles the tool to coordinate with triageQ, the companion screening tool for the same project, and addresses a review comment that the contrast was hard to read and that the red/green score colors were hard to tell apart. No calculation, parsing, or export logic changed. In the script, the only difference is one inline border color on the drill-down hint.

### Changed
- **Light theme.** Dark text on a light background replaces light text on near-black. Secondary and label text were darkened to about 5:1 contrast or better against their backgrounds. These ratios were estimated from the hex values and not measured with a contrast checker.
- **Colors follow triageQ's published palette.** The header is Deep Blue (#244467) with a Brand Blue rule, the logo mark is Amber (#EFBC54), and interactive accents are Brand Blue. The Calculate IRR button is a darker shade (#2a6aad) so its white label meets 4.5:1.
- **Typeface is Inter**, replacing Syne and DM Mono, matching triageQ. Numerals are tabular so score columns align. Inter loads from Google Fonts and falls back to Helvetica Neue or Arial when offline.
- **Favicon updated** to a Deep Blue rounded square with an amber "IRR" (SVG, PNG, and a square iOS version, all embedded). It replaces the blue-to-purple icon described under 2026-10-06. A `theme-color` meta tag was added.

### Added
- **Score bands carry a symbol as well as a color.** Values of 0.8 and above show a check mark in blue, values from 0.6 up to 0.8 show "!" in dark amber, and values below 0.6 show "×" in dark red. The symbols appear on the overall score, the per-research-question scores, and the table values. Green, amber, and red were previously the only cue. The cutoffs are unchanged, and the symbols are added in CSS only.

### Known open items
- The new theme has not been checked with a color-blindness simulator or a screen reader, or by the reviewer who raised the concern.

## 2026-10-06 — Other / Custom option, unit-level results, and scoring updates from the 9/2 validation

This release adds an **Other / Custom** option for coding sheets that are not one of the three built-in domains (with a choice of unit and coder columns), unit-level results for sheets without a paper level, and a fix for garbled symbols in the CSV export. It also updates several scoring rules after comparing the tool with the statistical lead's own scoring of the 9/2/2026 round (three coder pairs: Pair A, Pair B, and Pair C, which includes the statistical lead's own coding). His flattened 1/0 block reproduces his reported alphas (0.754, 0.609, 0.945) with the same recoding the tool uses, so his scoring could be compared with the tool's unit by unit. The comparison is under Validation.

### Added
- **Other / Custom option.** A fourth coding-sheet option for sheets that are not one of the built-in domains. The user chooses which columns are the unit and the coder (the tool suggests columns from common header names, and the built-in domains still require `Research Question ID` and `Reviewer`), then chooses which columns count toward IRR. No columns are preselected, and a notice beside the column picker and a flag on the results screen say the selection is manual. A sheet that matches none of the built-in domains now selects Custom automatically. Previously it silently borrowed Automated Scoring's column list. The free-text, numeric and multiselect rules apply only where field names match this project's, and the quantitative rule does not apply. Plain whole-number unit IDs are accepted in Custom mode, whereas the built-in domains skip them as template artifacts.
- **Unit-level detail for sheets without a paper level.** In Other / Custom mode, and for a built-in sheet without a `Paper ID` column, each coder pair now expands to the alpha for each unit (research question ID, or the chosen unit column) in place of the pair > paper > RQ view, which had nothing to open without a paper level. Units appear in natural order (1, 2, 10) and show the research question text as a label when the sheet has a `Research Question` column. The CSV and Excel exports include a matching "Coder Pair Detail" section with a Unit column. Built-in sheets with a `Paper ID` column are unchanged.
- **Warning for missing required columns.** If a sheet in a built-in domain has no `Research Question ID` or no `Reviewer` column, the tool now says so and points to Other / Custom. Previously it produced no results without explanation. In Custom mode, it asks the user to choose the unit and coder columns.
- **Favicon.** The tool now has a browser-tab icon that matches the IRR logo in the page header (blue-to-purple gradient, rounded square, white "IRR"). It is embedded in the HTML file, so the tool is still a single file. A PNG version is included for browsers that do not support SVG icons, and a square version for iOS home screens.
- **Qualitative vs quantitative metrics (Item Generation and Formative Feedback only).** A metric counts as quantitative when the coder entered a real value in its min or max field, including text such as "mean=4 (sd=3.34)". When the two coders disagree on this for a matched metric, the sections are still the same metric, but a blank against an N/A in any value field (everything except `analysis type`, `category`, `type`, `assessment tool`, and `truth`) is a disagreement. Identity fields are compared normally. When both coders are quantitative, or neither is, blank against N/A remains an agreement. The rule is off for Automated Scoring and for sheets with no detected or selected version, and it needs the metric min and max columns to be selected. Records now keep whether a missing cell was truly blank or an explicit N/A-type entry, which this rule needs. On the 9/2 sheet it moved Pair B from 0.713 to 0.598 and left the other two pairs unchanged.
- Considered and rejected: scoring every value field as a disagreement in a mixed pair. It follows the literal wording of the statistical lead's rule but overshot his scoring by up to 0.03, while the narrower blank-vs-N/A rule stays within 0.011 of it.

### Changed
- **Nonmetric fields that every coder left blank or marked N/A are now kept and scored as agreement.** Previously they were dropped from the calculation. Per the statistical lead, blank and N/A are the same answer in nonmetric fields: two coders with nothing there (both blank, both N/A, or one of each) agree, and nothing there against a real answer is a disagreement. The "every coder left it blank" pruning step now applies only to metric fields (`Metric{n}-...` and `MetricMatch{n}-...`), where it removes metric slots nobody used. On the 9/2 sheet this restored 4, 8, and 7 agreements per pair, all in `Bias / Fairness Type`, where N/A is a common dropdown choice, and moved the pair figures by less than 0.006.
- **Order-independent comparison now covers every multiselect field, not only column names ending in "list".** Added: `Metric{n}-analysis type`, `Metric{n}-category`, `Metric{n}-truth`, `AI Innovation`, `Bias / Fairness Type`, `Prompting techniques`, `Education Segment`, `Education Content`, `Feedback Content`, `Training source`, and `Testing source`, matching the coding sheet's own "Multiselection" data type. Previously "Evaluative Review, Pilot testing" and "Pilot testing, Evaluative Review" counted as a disagreement. The statistical lead scores them as agreement. On the 9/2 sheet this moved Pair A from 0.688 to 0.706 and Pair B from 0.706 to 0.713.
- **The percent-versus-decimal rule is narrowed to min, max, and difference fields.** The rule that treats 3.89 and 0.0389 as equal previously applied to any field whose name contained number, total, count, min, max, baseline value, or baseline difference, so two unrelated counts that differed by a factor of 100 (such as 2 and 200 models) were scored as equal. It now applies only to fields whose names contain min, max, or difference: a metric's min and max, and the baseline value and difference fields that belong to them. The statistical lead's reasoning is that only values that can be reported as either a percentage or a proportion should be treated this way. Plain numeric normalization (85 equals 85.0, and 85% is read as 0.85) still applies to every numeric field. No 9/2 figure changed.
- **The in-app methodology note was rewritten to describe the current rules.** It now covers the nonmetric missing-value rule, the quantitative rule for Item Generation and Formative Feedback, the percent-versus-decimal rule, and order-independent multiselect comparison, and it refers to the statistical lead's method instead of naming an individual. No calculation changed.
- **The "Active" badge was removed from the version cards.** It did not carry information.
- **The footer credit now names Claude Sonnet 5**, matching the AI disclosure in the white paper. It previously named Claude Sonnet 4.6.
- **The empty-state message no longer mentions configuring metrics.** The metric selector was removed on 2026-07-14, but the message still listed it as a step.

### Fixed
- **CSV export showed garbled symbols in Excel** (`Ã—` for × and `Î±` for α). The file is UTF-8, but Excel assumes an older encoding unless the file starts with a byte-order mark. The export now includes one. The Excel (.xlsx) export was not affected.

### Validation
The statistical lead's 1/0 rows, restricted to the fields the tool scores (so that free-text fields the tool excludes do not count), with two metric sections in RQ 367.1 rescored as disagreements at the statistical lead's direction, against the tool's output. Pair C leaves out RQ 368.1, a rejected paper that his sheet does not contain.

| Pair | Tool before | Tool now | Statistical lead, tool's fields | Gap now |
|---|---|---|---|---|
| Pair A | 0.682 | 0.706 | 0.717 | −0.011 |
| Pair B | 0.702 | 0.598 | 0.601 | −0.002 |
| Pair C | 0.949 | 0.938 | 0.942 | −0.004 |

The statistical lead's own reported figures were 0.754, 0.609, and 0.945. The difference from the "tool's fields" column is mostly the free-text fields he scores by meaning (about 0.037 for Pair A and 0.019 for Pair B). The statistical lead confirmed that RQ 367.1 metrics 5 and 6 should have been scored as disagreements, so his Pair B figure was too high and needs recalculating.

### Known open items
- **A coder who skips a whole section.** The statistical lead scores this as a disagreement across the section (for example, the fairness fields in RQ 363.1). The tool does not implement it: because blank and N/A are the same answer in nonmetric fields, a skipped section against an N/A in a dependent field scores as agreement. Implementing it needs a definition of "section".
- **Metrics that share no identifying fields.** The tool pairs them as one matched metric and compares them field by field, a behavior added on 2026-07-15. The statistical lead treats two such metrics as different, each disagreeing on every field, and notes that this should not happen when coders complete an initial review together but still does. A trial of his rule changed three 7/15 pairs by 0.03 to 0.14 and moved them away from his highlighted scoring, so the tool was left unchanged. The case did not occur in the 9/2 round.
- **Rejected papers.** The combined coding sheet still contains rejected papers, and the tool cannot tell (the Inclusion Decision column read "Strong yes" or "Weak yes" for RQ 368.1). Remove their rows before uploading. Including RQ 368.1 raised Pair C by about 0.012.
- Pair A is still 0.011 below the statistical lead on the same fields. The difference is concentrated in RQs 353.1 and 356.1 and is probably metric pairing, but it has not been traced.
- The multiselect field list is hard-coded. A new multiselect field in a future coding sheet version needs to be added to it.

## 2026-09-30 — Main file renamed to index.html

Renamed `irr_calculator.html` to `index.html` so the tool is served at the repository root when hosted (for example, on GitHub Pages). No code changes: the tool does not reference its own filename, and exported files (`irr_results.csv`, `irr_results.xlsx`) are named independently of it.

### Changed
- Main tool file is now `index.html`.
- README "Getting Started" now says to open `index.html`.
- Links, bookmarks, or documents that point to `irr_calculator.html` need to be updated to `index.html`.

## 2026-09-02 — Formative Feedback enabled in the UI, IG/FF auto-detect tiebreak

Confirmed the 191-field Formative Feedback column definition (added 2026-07-15) against a fresh copy of the domain's Feature Descriptions template — exact match, no additions or removals needed. However, the UI itself still had the Formative Feedback option locked out from before that column definition existed, which meant the completed backend was unreachable.

### Fixed
- **Formative Feedback card was hardcoded disabled.** The version-selector card carried a `disabled` class with a "Soon" badge and "Not yet available" subtitle left over from before the FF column definition was populated. Card is now active like Automated Scoring and Item Generation.
- **Formative Feedback couldn't be selected at all.** `renderVersionCards()` only attached a click handler to the Automated Scoring and Item Generation cards (`if (k !== 'ff')`), so clicking the FF card did nothing even once its `disabled` styling was removed. Now attaches to all three.
- **Auto-detection could never surface Formative Feedback, even after the above fixes.** Item Generation and Formative Feedback had byte-identical `signature` arrays (`Metric1-analysis type`, `Metric1-category`, `Bias / Fairness Type`). `detectVersion` keeps the first version to reach the top score on ties, and `ig` is declared before `ff` in `SHEET_VERSIONS`, so any FF sheet would have silently auto-detected as Item Generation. Added `Feedback usage reported` — a Formative-Feedback-only column from the domain's Feature Descriptions template (Research Question Design section, not itself used for IRR) — to FF's signature as a tiebreaker. Unconfirmed whether this column name is guaranteed absent from real Automated Scoring / Item Generation exports; worth checking the auto-detect banner the next time an actual FF sheet is uploaded.

## 2026-07-15 — Multi-round validation, metric-matching fix, schema updates for two more domains

Validated the tool against a second, independent round of real coding data (7/15/2026, five coder pairs) using the statistical lead's actual cell highlighting as ground truth, the same method used to validate the previous release. That process surfaced one more real algorithm bug and several coding-scheme schema updates.

### Added
- **Descriptive metric fields excluded as free text.** `Metric{n}-min source`, `Metric{n}-max source`, `Metric{n}-min baseline`, and `Metric{n}-max baseline` (for any metric number) added to the free-text exclusion list. Confirmed against the statistical lead's own designation rows: he scores these as agreement based on whether they describe the same underlying thing (e.g. "KNN(all without subtopic)" vs. "KNN-all~T", or "Neuroticism subscale" vs. "neuroticism"), not on exact wording — a paraphrase judgment no exact-match tool can replicate. Excluding them avoids manufacturing disagreements the statistical lead never made. (Note: this does *not* cover `...baseline value`, `...baseline difference`, or `...baseline significant` — those hold actual numbers/verdicts and are still compared normally.)
- **Percent-vs-decimal numeric equivalence.** A numeric field entered as a percentage point by one coder and the same quantity as a decimal fraction by the other (e.g. `3.89` vs. `0.0389`) now compares as equal. Confirmed against the statistical lead's own designation rows, which score these as agreement rather than disagreement.
- **Formative Feedback column definition.** This sheet version previously had an empty placeholder column list. Populated with the 191 fields marked "Used for IRR? = Y" in the domain's Feature Descriptions template, with the same v0.0.7 field renames applied as Item Generation (see below). Flagged for follow-up: this domain's template marks `Metric{n}-Additional evaluation method notes` as used for IRR, unlike Item Generation — currently still excluded as free text pending confirmation with the statistical lead on whether that's intentional or another documentation lag.
- Whitespace/case-tolerant column-name matching (`normColName`) applied consistently across version auto-detection, default column pre-selection, and the "does this metric column have any data" check. Real exports have contained stray leading/trailing spaces on headers (e.g. `"Domain "`, `"Metric1-min baseline "`); these no longer cause a column to be silently treated as absent or empty.

### Fixed
- **Metric matching no longer requires positive content overlap to pair two metrics.** Previously, if two coders logged the *same number* of metrics but described them in completely different terms (zero shared identity-field content), the matcher left them "unmatched," which triggered the harsher forced-full-disagreement rule intended for genuine count imbalances. Confirmed against a real case where two coders' single metric shared no identity-field agreement at all, yet the statistical lead scored it as an ordinary (if total) mismatch, not a forced-absence disagreement. The matcher now always pairs up to the smaller side's count, falling back to same-slot-number pairing when content gives no signal; "unmatched" is reserved for a metric with no counterpart slot left at all.
- `getMetricColsWithData` was doing an exact-key lookup against raw row data, which could silently fail (and wrongly conclude a column had no data anywhere) if the actual header had different whitespace than the version definition. Now resolves through the same whitespace-tolerant matching as everything else.

### Changed
- **Item Generation field names updated to v0.0.7.** `Fairness acknowledged` → `Bias/Fairness acknowledged`, `Bias / Fairness Evaluated` → `Bias / Fairness Type`, confirmed against the domain's Feature Descriptions template ("Used for IRR?" column) cross-referenced with the coding sheet's own version-history log.

### Known open items
- **Automated Scoring's field names have not been updated** and still reference the pre-v0.0.7 names. Unconfirmed whether this domain received the same rename — needs the same kind of Feature Descriptions template used for Item Generation and Formative Feedback before it can be updated with confidence.
- Two of the five 7/15 coder pairs (the two with the fewest shared research questions) still show a real gap between the tool's output and the statistical lead's highlighted ground truth (~0.04–0.14) after this round of fixes. No further bug was identified after direct unit-level tracing; flagged as likely sample-size sensitivity rather than a known-and-unfixed defect, but not fully explained.

### Validation
Re-ran the full validation process against the 7/15/2026 round (5 coder pairs, 6 coders, 36 RQs), reconstructing each pair's alpha independently from the statistical lead's actual cell highlighting and comparing to the tool's output. Three of five pairs landed within 0.01–0.04 of ground truth; see "Known open items" above for the two that didn't.

## 2026-07-14 — Metric realignment, corrected missing-value handling, validated against hand-calculated figures

This is the most significant methodology change since the tool's initial pooled-coincidence-matrix engine. Every item below was diagnosed against the coding team's actual hand-calculated IRR sheet and confirmed field-by-field before implementation.

### Added
- **Metric realignment.** Metric fields are now matched across coders by content (via shared identifying fields — analysis type, category, type, assessment tool, truth) before comparison, instead of comparing `Metric1` to `Metric1` by slot position. Two coders who list the same metrics in a different order no longer produce false disagreements.
- **Forced disagreement for unmatched metrics.** A metric identified by one coder with no counterpart on the other side now counts as a full disagreement across all of its sub-fields, regardless of the sub-fields' own content — matching the coding team's actual practice.
- **Missing-value equivalence bucket.** Within a matched metric, blank / `N/A` / `#VALUE!` (and other spreadsheet error strings) are now treated as one equivalence class: bucket-vs-bucket is scored as agreement, bucket-vs-real-value as disagreement.
- **Blank-vs-filled scored as disagreement.** A field left blank by one coder but filled in by the other is now counted as a genuine disagreement. Previously it was silently excluded from the calculation as "missing data," which understated disagreement wherever this occurred.
- `#VALUE!`, `#N/A`, `#REF!`, and `#DIV/0!` added to the recognized missing-value tokens.
- `Metric{n}-evaluation results` and `Metric{n}-Additional evaluation method notes` (for any metric number) added to the free-text exclusion list — confirmed these are never included in the coding team's own manually-curated IRR column set.

### Changed
- **Overall figure is now a simple average of the per-pair α values**, not a single pooled calculation across every unit from every pair. Previously, a coder pair with more coded research questions had disproportionate influence on the Overall figure; now every pair counts equally, matching how the figure is actually used and reported.
- The tool now reports a **single Krippendorff's α** using the recoding methodology described above. The previous "pooled" calculation (literal field values as categories, matching a since-superseded reference script) has been removed from both the UI and the underlying computation — it was a secondary/reference figure that wasn't being used.

### Removed
- The "pooled" alpha calculation and its accompanying second column/value everywhere it was displayed (summary card, coder-pair table, paper/RQ drill-down, CSV and Excel exports).
- Vestigial column-type detection (nominal/ordinal/interval badges and manual override buttons) — confirmed dead: the underlying calculation has used nominal exact-match for every field regardless of badge for some time, so the badges no longer reflected anything the tool actually did.
- An entire disconnected metric-selector UI (Krippendorff's Alpha / Pairwise % / Cohen's κ / Fleiss' κ checkboxes) — confirmed none of the latter three were ever wired to any displayed output, and deselecting even the alpha checkbox had no effect on what was calculated.
- Several other dead functions and unused CSS left over from earlier iterations of the tool (old matrix-based pairwise agreement helper, unused parsing helpers, superseded accordion styling).

### Validation
Reconstructed a coder pair's raw coding data directly from the source spreadsheet and ran it through the current recoding + realignment + bucket-equivalence logic. Result matched the pair's hand-calculated α to within 0.0013 (0.6743 calculated vs. 0.673 hand-calculated) — the closest the tool has come to reproducing a human reference figure since this project began.

## Earlier

- Initial release: pooled coincidence-matrix engine, matched against a reference Python script (`compute_irr.py`) using nominal exact-match for all field types.
- Investigated and abandoned a metric-slot-alignment approach (v2) after concluding slot mismatches were "too rare to matter" — later revisited and disproven by the findings above, which led directly to this release's realignment work.
- Diagnosed and documented a data-integrity issue (dropped reviewer entries) affecting one coder pair's results.
- Added free-text field exclusion for narrative columns (Research Question, Tested LLM Model & Version Used, Tested Model & Techniques List, Baseline list).
