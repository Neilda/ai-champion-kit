---
name: mini-app-builder
description: Build a small working tool (an HTML or React artifact) shaped around one real, repeatable workflow, for someone other than the builder to use. Use when someone describes a recurring task and wants a tool for it (tracker, calculator, checklist, generator, intake form, simple dashboard), or asks to turn a process into something their team can open and use.
license: CC-BY-4.0 (credit Neilda Pacquing Gagné, github.com/Neilda/ai-champion-kit)
metadata:
  author: Neilda Pacquing Gagné
  source: https://github.com/Neilda/ai-champion-kit
---

# Mini-App Builder

Turn a described workflow into a working tool someone can actually use, not just a demo. This is stage 5 on the AI-native maturity ladder (see the maturity-check skill): small, purpose-built, shaped around one real workflow, used by someone other than the builder.

## Why this shape

Two failure modes, in opposite directions. Build too little and it's the same one-off chat artifact wearing a nicer border, useless the moment the workflow varies slightly from the demo. Build too much and it's a platform for a workflow with three users, over-engineered before anyone's touched it. The ladder names the real failure mode directly: building for an imagined user. Mini apps succeed when they encode a real, specific, weekly workflow. The fix is scoping tightly to the workflow one specific person actually does, not the general-purpose version of it.

## Step 1: Interview the workflow, not the feature request

People describe the tool they picture, not the workflow underneath it. Ask about the workflow before the tool:

- What do you do, in order, right now — today, by hand, or spread across a few tabs?
- How often, and who else does this same thing?
- What's the input at the start, and what does "done" look like at the end?
- Where does it currently break, stall, or get tedious?
- Would a teammate use this without you walking them through it first?

If the honest answer to the last question is no, the real scope is stage 3 (an artifact used in chat), not stage 5 (a tool someone else opens). That's a fine place to be. Name it accurately rather than dressing up a personal tool as a team one.

## Step 2: Scope to one workflow, refuse the platform version

Before building, state the workflow back in one sentence: "this takes [input] and produces [output], for [who], repeatably." Everything the tool does should trace to that sentence — anything that doesn't, drop or defer and say so.

Watch for the platform version sneaking back in through "while we're at it, could it also..." Ask whether the addition serves the same workflow or a different one. A different workflow is a different tool, even if it would only take five minutes to bolt on.

## Step 3: Build it as a working artifact

If a frontend or design skill is available, read it before building anything visual; it's the difference between "looks like every other AI-made app" and a tool a team wants to open. Match the polish to the stakes: something opened daily earns real design attention, not a bare form.

Default to a single HTML or React artifact. If the tool needs to remember anything between sessions (entries, scores, a log), use the storage the artifact platform provides for that, and check that saved data survives a reload before calling it done. Browser `localStorage` can fail silently inside artifacts. Say plainly whether stored data is private to one person or visible to teammates.

Keep the surface area to exactly what the workflow from Step 2 needs:

- One primary action, obvious the moment it loads — not a settings screen posing as a home screen.
- Real, sensible defaults already filled in, not placeholder text asking to be configured before first use.
- An empty state and a "that input was wrong" state both handled — the first time anyone but the builder opens it, something will be missing or malformed.

## Step 4: Anti-overbuild check before calling it done

- Does it do the one workflow from Step 2, and only that workflow?
- Could the person who described the workflow hand this to a teammate right now, zero explanation needed?
- Is there a settings panel or "customize this" step that exists because it was easy to add, not because the workflow needs it? Cut it.
- Does it fake data anywhere it should ask for real input instead? Faking usually shows up as hardcoded sample rows — if it's there, flag it explicitly rather than letting it pass as real.

## Step 5: Hand it off and name the stage

Close by naming what just happened in ladder terms: this is a stage 5 mini app, the first version that leaves the builder's hands. Ask the honest next question, not the aspirational one — is anyone besides you actually going to open this next week? That's the real test of stage 5, not whether it runs today.

If wins are being logged, this is a clean one for the win-tracker skill — a built tool a teammate uses, not just a task done faster. If the natural next move is connecting it to a live data source instead of manual input, name that as stage 6 and stop there rather than building the live connection in the same pass — credentials, scopes, and an owner are a separate, harder problem worth its own conversation.
