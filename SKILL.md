---
name: persona-usability-audit
description: Use when a product needs a usability, clarity, or trust evaluation from the point of view of one specific non-expert user - before shipping an onboarding flow, jargon-heavy or dense copy, a chat/support surface, or any screen where computed/derived state (totals, pricing, permissions, allocations) updates as a side effect of unrelated user actions and might confuse or silently mislead someone.
---

# Persona Usability Audit

## Overview

Embody one narrow, explicitly-bounded persona interacting with the real product, and never let it resolve its own confusion using knowledge that persona wouldn't have. A separate later pass reads only the raw transcript and turns it into a constraint-aware fix list.

Two structural guarantees make this reliable:
1. The persona's ignorance is written down explicitly and re-read at every step — not assumed — so the model driving it can't unconsciously understand jargon a real person in that position wouldn't.
2. The session and the audit are two separate agent dispatches. The auditor reads only the transcript, never the live conversation, so it judges evidence instead of quietly forgiving confusion it remembers "helping" the persona through.

## When to Use

- Shipping or redesigning an onboarding flow
- Jargon or dense copy is suspected of losing non-expert users
- A chat/support interface needs a guardrail/consistency check
- Any feature with derived or recomputed state (pricing, permissions, resource allocation, dependency graphs, recalculated totals) that changes as a side effect of unrelated user actions
- Before a large copy/IA rewrite, to find the worst offenders first
- A regulated or trust-sensitive product needs a plain-language pass

**Not for:** pixel/visual QA, accessibility (screen-reader/contrast) audits, load/performance testing, or statistical A/B testing. This is a comprehension-and-trust audit, not those.

## Before You Start: Required Inputs

Ask the user (via `AskUserQuestion` or a plain question) for exactly three things before dispatching anything. Do not guess any of them, and record "none" explicitly if that's the answer rather than silently assuming it:

1. **Product + entry point** — URL, local dev-server command, CLI binary, or "no live instance — here are screenshots/specs."
2. **Persona** — fully specified, or "help me build one" → see `references/persona-construction.md`.
3. **Locked constraints** — compliance rules, brand-voice rules, architectural invariants the deliverable must never suggest violating.

## The Two-Pass Architecture

- **Pass 1** — one session-runner subagent that plays persona *and* observer combined (not two agents ping-ponging turns — impractical given the `Agent` tool's request/response shape). Dispatched via `Agent`. Produces only a transcript file.
- **Pass 2** — a separate auditor subagent, dispatched via `Agent` in a **later, separate response** — never in the same message as pass 1, since it depends on pass 1's output file. Reads only that transcript. Produces the deliverable.

Before dispatching pass 1, check what interaction surface is actually available: a browser-automation tool if the product is a web app, `Bash` + the CLI if it's a command-line tool, or — if there's no live instance — a read-only walkthrough of provided screenshots/specs, explicitly labeled lower-fidelity in the transcript header.

## Step 1: Construct the Persona

Read `references/persona-construction.md` if building one from scratch. Every persona needs, at minimum:
- Name + one-line demographic anchor
- Domain literacy stated positively (what they DO know)
- An explicit "Does NOT Know" list — re-read before each step
- Numeracy/math comfort ceiling
- Trust/risk mindset
- Reading behavior (skim speed, patience threshold, e.g. "abandons paragraphs longer than 3 lines after ~10s")

## Step 2: Dispatch the Session-Runner Agent

Fill this skeleton and dispatch via `Agent` (`general-purpose`, foreground — you need the transcript path before pass 2 can run). Subagents start with no context of their own, so substitute `[absolute path to this skill's directory]` with the real resolved path to wherever this skill is installed (e.g. `~/.claude/skills/persona-usability-audit` or a project-local `.claude/skills/persona-usability-audit`) before sending the prompt — a subagent can't resolve "this skill's directory" itself.

```
You are running a persona usability audit session. Maintain TWO roles in your
output at every step:

1. PERSONA — [persona name]. You experience the product in character per the
   spec below. You NEVER use outside/developer knowledge to resolve your own
   confusion. If something is unclear, you STAY confused and say so — do not
   silently figure it out.
2. OBSERVER — a neutral note-taker who logs friction immediately after each
   persona reaction, using the exact schema in transcript-log-format.md. The
   observer never hints, corrects, or helps the persona.

PERSONA SPEC:
[full filled persona-construction.md template]

PRODUCT / ENTRY POINT: [URL / CLI command / "no live instance — see description"]
INTERACTION SURFACE: [browser tool name available this session / Bash+CLI / read-only walkthrough]
LOCKED CONSTRAINTS (context only — do not evaluate compliance yourself): [list or "none specified"]

Before starting, read in full:
- [absolute path to this skill's directory]/references/session-script.md
- [absolute path to this skill's directory]/references/transcript-log-format.md

Run the applicable steps from session-script.md, one at a time, never batched.
Explicitly note any step you skip and why. [If this is a follow-up session:
run the incremental/derived-state script instead.]

Write your ENTIRE running transcript, including the required header, to:
[output path — default to this session's scratchpad, see Step 4]

Return ONLY: the transcript file path and a one-line step count. Do not
summarize findings — that is a separate pass.
```

Flat rules, non-negotiable: one script step per turn, never batched. The persona never uses outside knowledge to resolve its own confusion.

## Step 3: Dispatch the Auditor Agent

Only after pass 1 returns a transcript path, in a new response:

```
Read ONLY this file: [transcript path from pass 1]. Do not open a browser,
do not re-run the product, do not read any other conversation context.

LOCKED CONSTRAINTS — never recommend crossing these; if the clearest fix
would require crossing one, say so explicitly and propose the closest
compliant alternative instead:
[list or "none specified"]

Read this template and produce the deliverable in exactly this structure:
[absolute path to this skill's directory]/references/deliverable-template.md

Write the markdown deliverable to: [path]
[If requested] Also render a single self-contained HTML version to: [path]

Return: the file path(s) and the severity tally.
```

Rule: the auditor reads only the transcript. It must not invent facts the transcript doesn't support — if the transcript is ambiguous, the deliverable says so.

## Step 4: Render & Deliver

Default output location: this session's own scratchpad/temp directory, not the target project's repo — write there unless the user asks to persist the findings (e.g. into project docs or memory). A self-contained HTML render is optional polish for shareability, not required for completeness.

## Follow-Up Sessions: Derived/Computed State

If the first pass didn't test how the product's derived state responds to repeated related actions, run the incremental-scenario script (`references/session-script.md`, second section) as its own follow-up pass. This generalizes to any product with recalculated values — pricing, permissions, quotas, dependency graphs — not just finance.

## Quick Reference

| File | Read by | When |
|---|---|---|
| `references/persona-construction.md` | Orchestrator (+ user) | Before dispatching pass 1 |
| `references/session-script.md` | Session-runner subagent | Start of pass 1 |
| `references/transcript-log-format.md` | Session-runner subagent | Start of pass 1 |
| `references/deliverable-template.md` | Auditor subagent | Start of pass 2 |

## Common Mistakes

- Persona "cheating" using dev/insider knowledge to resolve its own confusion — forbidden. Tell-tale sign: the persona suddenly using a term from its own "Does NOT Know" list correctly.
- Batching multiple script steps into one turn — loses freshness of reaction; run one at a time.
- Spawning two separate agents to ping-pong persona/observer turns — impractical; one subagent maintains both roles explicitly in its output.
- Auditor reading the live conversation or re-running the product instead of only the transcript — contaminates judgment with hindsight.
- Treating CONFUSED-BUT-CONTINUES as lower priority than a visible BLOCKER — wrong. Silent wrong beliefs are flagged HIGH priority precisely because they're invisible.
- Proposing a fix that crosses a locked constraint — flag the conflict and propose the closest compliant alternative instead.
- Skipping the positive-moments log — the deliverable becomes one-sided and unusable as a trust-building document with stakeholders.
- Dispatching pass 2 in the same response as pass 1 — it needs pass 1's output file first; must be sequential.

## Origin

Originated from an audit of a financial goal-tracking app using a persona with explicit numeracy/jargon gaps. A follow-up run testing incremental additions surfaced a distinct failure mode — users not noticing that adding one new item silently recalculated other items' figures — which is why that scenario is called out as its own category rather than folded into the core script.
