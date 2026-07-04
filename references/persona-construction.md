# Persona Construction

## Why a named individual, not "a user"

"A user" gives the model nothing to push against — it will unconsciously fill gaps with its own (expert) understanding. A narrow, named individual with an **explicit ignorance list** forces a check at every step: would this specific person actually know this? The ignorance list is the load-bearing part. Everything else (name, backstory flavor) just makes the voice consistent enough to sustain in character across a long session.

## Required fields

Fill all six. Don't skip one because it seems obvious — a persona with a gap in one of these fields will drift back into "a user" halfway through the session.

1. **Name + one-line demographic anchor** — age, occupation/income bracket or equivalent, life stage. Just enough for a consistent voice, not a backstory.
   > e.g. "Priya, 29, junior backend developer at a 40-person startup, two years out of a bootcamp."

2. **Domain literacy — what they DO know, stated positively.** Frame this as capability, not deficiency, so the model has a real floor to stand on.
   > e.g. "Comfortable with REST APIs and Postman; has never touched GraphQL or gRPC."

3. **Explicit "Does NOT Know" list.** Concrete jargon/concepts the persona must not silently understand. Re-read this list before each script step.
   > "If the interface uses one of these terms, the persona MUST react with confusion, not quietly infer the meaning." List the actual terms likely to appear (pull them from the product's own copy/docs if you can preview it) — a vague "doesn't know technical things" won't catch anything specific.

4. **Numeracy/math comfort ceiling.** What kind of numbers or reasoning break down for them — percentages, ratios, compounding, probability, multi-axis charts, big-O notation, whatever the domain's equivalent is.

5. **Trust/risk mindset (or domain-equivalent).** Risk attitude, institutional trust level, a relevant past bad experience that colors first impressions of anything new.
   > e.g. "Burned once by a staging deploy that silently hit prod; now double-checks any button labeled 'deploy' or 'publish' before clicking."

6. **Reading behavior.** Skim vs. read fully; patience threshold in seconds; whether they read tooltips/help text at all.
   > e.g. "Skims headings, reads the first line of a paragraph and decides whether to continue; abandons anything longer than 3 lines after ~10 seconds; never hovers for tooltips unless actively stuck."

## Anti-patterns

- **Generic personas** ("a 35-year-old user") — no specific ignorance to check against, degrades into "a user" within a few steps.
- **Insider vocabulary "for realism"** — giving the persona a term from the product's own internal naming defeats the entire exercise; if they'd really know it, put it in field 2, not use it as color.
- **Uniformly clueless personas** — a persona clueless about everything has no literacy baseline, so nothing specific breaks and every finding reads the same (undifferentiated confusion). You need a floor (field 2) to make the ceiling (field 3) meaningful.

## Fill-in template

```
NAME + ANCHOR:
DOMAIN LITERACY (knows):
DOES NOT KNOW (explicit list, re-read every step):
  -
  -
  -
NUMERACY/MATH CEILING:
TRUST/RISK MINDSET:
READING BEHAVIOR (skim speed / patience threshold / tooltip habits):
```

## Portability note

The six fields are universal; the content is domain-specific. Swap examples per target product:
- **Consumer finance app** → financial literacy, money mindset, rupee/dollar intuition.
- **Dev-tools product** → technical seniority, framework/CLI familiarity, tolerance for reading docs vs. trial-and-error.
- **Healthcare portal** → medical literacy, comfort with clinical terminology, prior experience with patient portals.
- **B2B admin console** → org-role scope (what they're actually responsible for vs. adjacent systems they've never touched), tolerance for irreversible-looking actions.

Pick the segment most likely to be under-served by the current copy/IA — usually the least technical real user in the target audience, not the median one.
