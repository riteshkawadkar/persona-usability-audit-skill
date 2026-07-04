# persona-usability-audit

A [Claude Code](https://claude.com/claude-code) Skill for running a usability, clarity, and trust audit of a product from the point of view of one specific non-expert user — before shipping an onboarding flow, dense or jargon-heavy copy, a chat/support surface, or any screen where computed/derived state (totals, pricing, permissions, allocations) updates as a side effect of unrelated user actions.

## What it does

Instead of a generic "review this UI for clarity" pass, this skill drives an actual, narrowly-defined persona through your product — someone with an explicit list of what they *don't* know — and never lets that persona resolve its own confusion using knowledge a real person in that position wouldn't have. A separate pass then reads only the raw transcript of that session and turns it into a prioritized, constraint-aware fix list.

Two things make this different from asking an LLM to "pretend to be a user":

1. **The persona's ignorance is written down explicitly**, not assumed, and re-checked at every step — so the model can't unconsciously understand jargon a real person in that position wouldn't.
2. **The session and the audit are two separate agent dispatches.** The auditor reads only the transcript, never the live conversation, so it judges evidence instead of quietly forgiving confusion it remembers "helping" the persona through.

It also includes a scenario category most usability passes skip entirely: testing whether a user notices, understands, or trusts *derived state that changes as a side effect of an unrelated action* — e.g. adding one item silently recalculates another item's numbers. This applies well beyond finance: pricing, permissions, quotas, dependency graphs, anything with recomputed values.

## When to use it

- Shipping or redesigning an onboarding flow
- Jargon or dense copy is suspected of losing non-expert users
- A chat/support interface needs a guardrail/consistency check
- Any feature with derived or recomputed state that changes as a side effect of unrelated user actions
- Before a large copy/IA rewrite, to find the worst offenders first
- A regulated or trust-sensitive product needs a plain-language pass

**Not for:** pixel/visual QA, accessibility (screen-reader/contrast) audits, load/performance testing, or statistical A/B testing — this is a comprehension-and-trust audit, not those.

## Installation

Claude Code Skills live in a directory named after the skill, containing a `SKILL.md` file, either globally (available in every project) or locally (scoped to one repo).

**Global (available in every project):**
```bash
git clone https://github.com/<your-username>/persona-usability-audit.git ~/.claude/skills/persona-usability-audit
```

**Project-local (scoped to one repo):**
```bash
git clone https://github.com/<your-username>/persona-usability-audit.git .claude/skills/persona-usability-audit
```

(On Windows, the global path is typically `%USERPROFILE%\.claude\skills\persona-usability-audit`.)

No build step, no dependencies — it's plain markdown that Claude Code reads directly.

## Usage

Once installed, just describe the need in a Claude Code session — e.g. "audit the onboarding flow for someone who's never used a project-management tool before" — and Claude will pick up the skill automatically. You can also invoke it explicitly if your tooling supports named skill invocation.

The skill will ask you for three things before doing anything:
1. **Product + entry point** — a URL, a CLI command, or a note that there's no live instance and it should work from screenshots/specs instead.
2. **Persona** — describe one, or ask the skill to help you build one (see `references/persona-construction.md`).
3. **Locked constraints** — any compliance rules, brand-voice rules, or architectural invariants the resulting recommendations must never suggest violating (or "none").

It then runs a two-pass process: one subagent drives the product in character and writes a transcript; a second, separate subagent reads only that transcript and produces a 6-section markdown report (journey summary, terminology table, hardest-to-communicate concept, verbosity audit, trust gained/lost, and a prioritized fix list).

## File structure

```
SKILL.md                              # entry point: overview, when to use, the two-pass dispatch procedure
references/
  persona-construction.md             # how to build a rigorous, non-generic persona
  session-script.md                   # the ordered scenario script, incl. the derived-state follow-up
  transcript-log-format.md            # the structured logging schema used during the session
  deliverable-template.md             # the 6-section report structure the audit produces
```

## Origin

This came out of an audit of a financial goal-tracking app using a persona with explicit numeracy and jargon gaps. A follow-up run — testing what happens when items are added one at a time — surfaced a distinct failure mode: users not noticing that adding one new item silently recalculated another item's figures. That's why the derived-state scenario is called out as its own category in `session-script.md` rather than folded into the core script.

## Contributing

Issues and PRs welcome — in particular, additional worked persona examples for domains beyond consumer finance and dev tools, and refinements to the transcript log schema based on real runs.

## License

[MIT](LICENSE)
