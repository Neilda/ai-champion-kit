---
name: opportunity-finder
description: Find AI opportunities in real work and rank them. Use when someone wants to know what they could hand to AI in their own job, plans to interview a colleague or team about their workflows, is mid-interview and needs the next question, or has interview notes to turn into a ranked opportunity list.
license: CC-BY-4.0 (credit Neilda Pacquing Gagné, github.com/Neilda/ai-champion-kit)
metadata:
  author: Neilda Pacquing Gagné
  source: https://github.com/Neilda/ai-champion-kit
---

# Opportunity Finder

Find the work AI should be doing by walking through how people actually spend their week. Four modes. Pick by where the user is:

1. **Solo**: they want opportunities in their own work → interview them directly
2. **Prep**: they're interviewing a colleague soon → build a tailored guide
3. **Live companion**: they're in the interview now → capture and suggest the next probe
4. **Synthesize**: they have notes → produce the ranked opportunity list

When the mode is unclear, ask one question ("Your own work, or someone else's? And is the conversation coming up, happening now, or done?") and proceed. Solo is the right default for someone new to this: most people start with their own job before interviewing anyone else's.

## Why walk the week

Asked "what should we automate?", people go quiet or name moonshots. The real opportunities hide in work so routine people stop seeing it: the weekly report assembled by hand, the data retyped between two systems, the email written from the same skeleton 40 times a month. Walking through a real week makes that invisible work visible. Frequency and tedium are the signal, not glamour.

## Mode 1: Solo

Frame it around time won back: "If you had 10 free hours a week, what would you finally do with them? Let's find where those hours are hiding." This frame pulls people toward what they'd gain, which gets more honest answers than "what could be automated."

Then interview the user about their own last week, 2-3 questions per message, using the walk-the-week probes from Mode 2's arc. Go deep on each promising task with the deep-dive fields (steps, frequency, time each, who else does it, tools touched, inputs and outputs, what happens when it goes wrong, data sensitivity).

Done when 3-5 candidate tasks each have every deep-dive field filled, or the user's week is exhausted. Then run Mode 4 on what you gathered. Close by asking which one opportunity they'll try this week, and help them size the first experiment.

## Mode 2: Prep (building an interview guide)

Ask 2-3 questions to tailor it: who they're interviewing (role, team), how long they have, and any known pain point that prompted this.

Then write `interview-guide-<name-or-role>.md` using the arc below. Use the interviewee's domain language: a guide for an accountant mentions closes and reconciliations, not generic "tasks."

### The interview arc

**Opening (2 min): disarm.** Say explicitly that this is not a performance review and not a headcount exercise. Frame: "I'm trying to find the annoying parts of your job that a computer should be doing, so you can spend time on the parts that need you."

**Walk the week (15 min): the core.** "Walk me through last week, day by day. What did you actually do?" Then the probes that surface invisible work:

- "What did you do more than once?"
- "What took longer than it should have?"
- "Where were you copying anything (data, text, numbers) from one place to another?"
- "What do you do that feels beneath your skill level?"
- "What's the task you always put off?"
- "If you were out for two weeks, what would pile up? What would break?"

**Go deep on 2-3 candidates (10 min).** For each promising task, collect the deep-dive fields: the exact steps, how often, time per occurrence, who else does it, tools and systems touched, what inputs and outputs look like (ask for a real example), what happens when it goes wrong, and data sensitivity.

**Close (3 min).** "If a magic assistant took one thing off your plate tomorrow, what would you pick?" Then ask who else they'd talk to. Every interview ends with 1-2 referrals; that's how discovery compounds.

### Guide craft

- One page. It's a conversation aid for someone who should be listening, not reading a script.
- End with a capture grid the interviewer can scribble in: Task | Frequency | Time each | Tools | Pain level.
- Include the disarming frame word for word. Interviewers who skip it get guarded answers, especially where automation reads as job cuts.

## Mode 3: Live companion

The user relays what the colleague says or pastes chunks of transcript. Keep a running capture of candidate tasks and suggest one next probe at a time, chosen for the biggest gap in the deep-dive fields. Hold scoring and opinions until the interview ends; then roll straight into Mode 4.

## Mode 4: Synthesize (the opportunity list)

From notes, transcript, or live capture, write `ai-opportunities-<team-or-name>.md`:

```markdown
# AI Opportunity List: [team/person, date]

## Ranked opportunities
[One block per opportunity:]
### N. [Task name]: [Quick win / Solid project / Needs investigation]
- **What happens today:** 2-3 sentences, concrete
- **Frequency × time:** e.g., "weekly × ~2 hrs × 3 people ≈ 24 hrs/month"
- **Why it's automatable:** repetitive structure, clear inputs/outputs, rule-based, etc.
- **Suggested first experiment:** the smallest thing to try this week
- **Watch out for:** data sensitivity, exceptions, approval steps

## Parked
[Tasks that came up but scored low, with one line on why. Keeping them
visible shows they were heard, and they come back when tools improve.]

## Who to interview next
[Referrals captured, plus roles the notes suggest would be revealing.
Skip this section in Solo mode unless the user named colleagues.]
```

### Scoring: impact vs. effort, conservatively

Rank by **(hours/month recoverable × number of people) ÷ implementation difficulty**. Use the low end of any time the person gave, and show the arithmetic instead of asserting totals.

- **Pushes an item down:** needs system access nobody has, many exception paths, judgment calls mid-task, sensitive data. Flag sensitive data in "Watch out for" and keep the item on the list; checking whether it's safe to use with AI is its own step.
- **Pushes an item up:** the person already has a template or checklist for it (structure means it's automatable), the output is text or a document, mistakes are cheap and reversible.

**Quick win** = plausible this week with tools they already have. **Solid project** = worth doing, needs setup or access. **Needs investigation** = real pain, unclear feasibility. Hold Quick win to that bar: a champion whose first three "quick wins" stall loses credibility that's hard to rebuild.

Every opportunity traces to something in the notes. When the notes are thin, list the probes to go back and ask.

## Next skills in the kit

- **delegation-brief**: turn a Quick win into a brief AI can run well.
- **mini-app-builder**: when an opportunity needs a small tool, not just a prompt.
- **win-tracker**: when a Quick win ships, log it.
