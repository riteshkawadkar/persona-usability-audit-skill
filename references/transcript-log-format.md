# Transcript Log Format

## Role recap

The persona narrates its verbatim in-character belief at each step. The observer logs objectively, immediately after, and never feeds hints back — the observer's job is evidence collection, not tutoring.

## Required file header

Write this once, at the top of the transcript, before Step 1:

```
PERSONA SPEC USED: [paste the filled persona-construction.md template]
INTERACTION SURFACE: [browser tool / CLI / read-only walkthrough — and if the
  latter, note explicitly this run is lower-fidelity than a live session]
LOCKED CONSTRAINTS GIVEN: [list, or "none specified"]
DATE:
PRODUCT ENTRY POINT TESTED:
```

The auditor (pass 2) needs no context beyond this one file — the header must be self-sufficient.

## Per-step schema

For every script step, log in this order:

```
### Step N — <name>
[PERSONA]-THOUGHT: <verbatim in-character belief, first person, as actually
  thought — not a paraphrase or summary>

OBSERVER:
- ACTUAL-MEANING: <ground truth — what the UI/copy/number actually represents>
- GAP: <one-line diagnosis of the mismatch, or "none">
- SEVERITY: <BLOCKER | CONFUSED-BUT-CONTINUES | MINOR | POSITIVE>
```

Severity definitions:
- **BLOCKER** — persona would abandon the product here.
- **CONFUSED-BUT-CONTINUES** — proceeds without understanding. Flag this as *more* dangerous than a visible BLOCKER whenever the domain has real consequences for silently-held wrong beliefs (money, health, permissions, irreversible actions) — the user is now trusting something they don't understand.
- **MINOR** — momentary friction that self-resolves.
- **POSITIVE** — something that worked. Log these too, or the transcript (and downstream deliverable) becomes one-sided and unusable as a trust-building document with stakeholders.

For the incremental/derived-state follow-up script, add two more fields per addition step:
```
- STATE-DELTA: <exactly what changed for each previously-existing
  item — name it, before-value, after-value>
- TREND-NOTE: <does this step's confusion look better, worse, or differently-
  shaped than the previous addition step>
```

## Cumulative trackers

Keep these running across the whole session (append to, don't reset per-step):

- **Jargon-fail log** — exact term + the exact sentence/label it appeared in + which step.
- **Misread-numbers log** — what the number actually said vs. what the persona believed it meant.
- **Text-quality notes** — tag each flagged copy block as `MISSING` (no explanation was there at all), `PRESENT-BUT-TOO-TECHNICAL`, or `PRESENT-BUT-TOO-LONG-SO-SKIPPED`.
- **Positive-moments log** — what worked and why (trust gained, a correct unaided inference, clear plain-language copy).

## Formatting

One continuous markdown file, chronological, so the auditor can read top-to-bottom without cross-referencing other files or conversation history.
