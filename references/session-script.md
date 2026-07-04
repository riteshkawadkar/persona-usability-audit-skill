# Session Script

Run one step at a time, never batched — the persona reacts fresh to each step, and the observer logs immediately after, before the next step runs. If a step doesn't apply to this product, skip it explicitly in the transcript ("Step N skipped: no chat interface exists") rather than silently reordering or dropping it.

## Core script

1. **Cold first impression.** Land on the entry point unauthenticated (or in whatever state a brand-new user would first see). Capture the trust read before any interaction: what does the persona think this product does, would they trust it, first verbatim reaction.

2. **Onboarding / first-run flow.** Walk it exactly as presented, no skipping even if confused. This is usually the best-written part of a product and sets an expectation the rest may not sustain — worth establishing as a baseline.

3. **Core feature, 2+ concrete scenario variants, one at a time.** Don't just exercise the feature once — different inputs surface different confusions. Pick variants that stress different edges of the same feature (e.g. a typical case, an edge case, a case the product treats specially).

4. **Dashboard/summary-state cold review.** After setup is complete, look at the overview/summary screen fresh. What do the numbers, labels, and statuses mean *right now*, with no further hints.

5. **Secondary view testing one subtle cross-cutting concept.** Find a concept that threads multiple screens (a status distinction, a computed-vs-entered value, a shared resource split across contexts) and test it somewhere it's less obvious than the primary screen.

6. **Conversational/chat interface, if present.** Ask several paraphrases of the same underlying question in the persona's own voice, plus exactly one adversarial or out-of-scope question to check guardrails. Quote responses verbatim in the log.

7. **Settings/advanced screen a novice might stumble into.** Navigate there in character, as if poking around. Does it feel safe to touch, or scary? Would the persona ever find it unprompted?

## Incremental / derived-state follow-up script

Run this as its own **separate pass** if the core script didn't test it — it's a distinct scenario category, not a variant of step 3. The failure mode here (missing a side effect on *other* state) differs from a single confusing screen's failure mode, and it generalizes to any product with recalculated values: pricing, permissions, resource allocation, dependency graphs, quotas — not just finance.

Procedure:
1. Create one item. Observe the resulting state fully (not just the new item — the whole relevant view).
2. Add a second item. Diff what changed against step 1's state, **including whether the first item's numbers/labels/status changed** as a side effect.
3. Add a third, fourth, etc., one at a time. Diff against the immediately-preceding state each time.

At each addition, log:
- Did any previously-existing item's state visibly change?
- Did the persona notice unprompted, or only when told to re-check?
- If noticed, could they correctly explain *why* it changed, using only what the product told them (no insider knowledge)?
- Was there any UI signal that a recalculation happened (toast, loading state, diff indicator, timestamp) or was it silent?

Track a **trend** across the additions as its own finding — does confusion increase, decrease, stay flat, or change shape each time? Does the persona ever independently form the correct mental model, or does every addition surprise them for a structurally different reason? This trend line matters as much as any single step's severity rating.
