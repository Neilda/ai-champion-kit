---
name: show-your-work-post
description: Turn an AI workflow win into a short internal show-and-tell post (Slack, Teams, wiki, email) that makes colleagues think "I could do that too." Use when someone wants to share how they used AI at work, write up a win for a team channel, or get colleagues to adopt a workflow they just described.
license: CC-BY-4.0 (credit Neilda Pacquing Gagné, github.com/Neilda/ai-champion-kit)
metadata:
  author: Neilda Pacquing Gagné
  source: https://github.com/Neilda/ai-champion-kit
---

# Show-Your-Work Post

Turn one person's AI workflow win into a short internal post that spreads the practice. AI adoption inside orgs moves person-to-person: someone sees a colleague — same job, same tools, same constraints — do something in 10 minutes that used to take 2 hours, and thinks "I could do that." This skill manufactures that moment in written form.

## What makes these posts work

The post is a recipe, not a trophy. Readers don't adopt because they're impressed; they adopt because they can picture themselves doing it *tomorrow*. Everything below serves replicability:

- **Specific beats impressive.** "Cut invoice-matching from 3 hours to 20 minutes" beats "AI transformed my workflow." Real task names, real numbers, real tool names.
- **Show the actual prompt or steps.** The #1 thing readers want is the thing they can copy. If there's a prompt, include it verbatim (scrubbed of sensitive details). If it's a multi-step flow, number the steps.
- **Include the imperfection.** One line about what didn't work on the first try, or what the AI still gets wrong, does two jobs: it makes the post credible (nobody trusts a flawless story) and it pre-empts the "yeah but it hallucinates" objection by showing the author already handles it.
- **Peer voice, not announcement voice.** This is a colleague talking, not comms. No "I'm excited to share," no "game-changer," no exclamation-point pileups. Plain, first-person, a little wry is fine.

## Gathering the story

Usually the win is already in the conversation — the user just described what they did. Pull from context first; ask only for what's missing, and keep it to at most 3 quick questions. The essentials:

1. What was the task, and how was it done before? (the "before" is what makes the "after" land)
2. What exactly did they do — tool, prompt, steps?
3. What was the result — time saved, quality improved, something new possible? Rough numbers are fine; label estimates as estimates. Never inflate, and never invent a number the user didn't give.

Also ask (or infer) where it's being posted — Slack, Teams, email, wiki — and match length norms: chat posts ~150-250 words; wiki/email can run longer with the same structure.

## Post structure

Default shape (adapt, don't force):

```
[Hook: the before/after in one line — lead with the pain, not the tool]

[2-4 sentences: what the task is, how it used to work, what I did instead]

[The copyable part: the prompt in a code block, or numbered steps]

[One honest caveat: what to watch for, what it gets wrong, what I still check]

[Handoff: "happy to walk anyone through it" / "prompt's here, steal it" —
an invitation, not a CTA]
```

**Example hook lines** (calibration for tone):
- "Our weekly pipeline report used to eat my Monday morning. Now it takes 15 minutes, and most of that is me double-checking."
- "I stopped writing onboarding emails from scratch. Here's the prompt that writes the first draft."

Write the post as `show-your-work-<topic>.md`, ready to paste. If the target is chat, no markdown headers — chat posts with H2s read as corporate comms, which kills the peer-voice effect. Bold sparingly, one code block max.

## Guardrails

- Scrub anything sensitive from prompts and screenshots-descriptions: client names, real figures, internal system names if the org is cautious. Ask if unsure — one "should this client name be in here?" beats a retracted post.
- Don't oversell reliability. If the user says the output still needs review, the post says so.
- If the win involves data or a tool the org hasn't approved, flag it to the user before polishing the post — a show-and-tell that triggers an IT incident sets adoption *back*. Point them to whatever AI-use policy their org has.

## After the post

Offer two follow-ups, once each: log the win with the win-tracker skill, and keep a list of anyone who replies "how do I do this?" Those people are the next interviews for the opportunity-finder skill, and future champions.
