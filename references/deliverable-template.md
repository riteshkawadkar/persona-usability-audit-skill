# Deliverable Template

This is what the auditor (pass 2) produces, from the transcript alone. Do not re-run or reinterpret the product — transcript text only. If the transcript is ambiguous on some point, say so rather than inventing a fact to fill the gap.

## Hard-constraints section (write this first)

Restate the locked constraints given in the dispatch prompt. Every recommendation below must be checked against them. If the clearest fix for a finding would require crossing a locked constraint, say so explicitly and propose the closest compliant alternative — never silently propose a violation, and never silently drop the finding because it's inconvenient to satisfy compliantly.

## 1. Journey Summary

Chronological, in the order the persona hit each step. One line per step: what happened, severity tag. End with a severity-count tally (BLOCKER / CONFUSED-BUT-CONTINUES / MINOR / POSITIVE counts).

## 2. Terminology Table

Columns:
| Jargon term | Persona's own words for the concept | Proposed plain-language replacement | Compliance flag |
|---|---|---|---|

Pull the "persona's own words" column from verbatim `[PERSONA]-THOUGHT` lines in the transcript, not paraphrased. Mark the compliance-flag column when a term is load-bearing for a locked constraint and can't simply be renamed — propose the compliant alternative in that cell.

## 3. Hardest-to-Communicate Concept

Identify the single concept causing the deepest/most recurring confusion in the transcript. Give a concrete before/after copy or visual/layout proposal — not "simplify this." Explain briefly *why* it's inherently hard to communicate (usually because it's probabilistic, conditional, multi-factor, or depends on state the user can't see).

## 4. Verbosity Audit

Before/after copy for the worst offenders found in the transcript's text-quality notes. Explicitly include screens tagged `MISSING` (needing MORE text / progressive disclosure), not only screens that need cutting — a verbosity audit that only shortens things is incomplete.

## 5. Trust Gained vs. Trust Lost

Two lists, each entry citing the step and the moment:
- **Lost** — pulled from `BLOCKER` and `CONFUSED-BUT-CONTINUES` entries where the transcript shows the persona's confidence in the product itself (not just a specific screen) eroding.
- **Gained** — pulled from `POSITIVE` entries. Do not skip this list even if it's shorter than "Lost" — an audit with no gained-trust entries is a signal to double check the transcript was read in full, not evidence the product has nothing working.

## 6. Prioritized Fix List

Order: `BLOCKER` first, then `CONFUSED-BUT-CONTINUES` (explicitly treat as HIGH priority, not lower than a visible blocker — silent wrong beliefs are worse than visible confusion in any domain with real consequences), then `MINOR`.

Tag each fix with what kind of change it needs: `copy-only` / `UI-change` / `needs-backend` / `research-needed` (use the last tag when the transcript flags something that looks like it might be a real bug rather than a comprehension issue, and it needs verification against the actual codebase before being treated as a copy fix).

For any finding from the incremental/derived-state follow-up script, make sure the fix addresses the *causal link* (why did this change, surfaced to the user), not just the end-state legibility of a single screen.

## Output format

Markdown is required. A single self-contained HTML render (inline CSS, no external dependencies) is optional polish for shareability — produce it only if asked.
