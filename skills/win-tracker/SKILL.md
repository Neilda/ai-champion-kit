---
name: win-tracker
description: Log AI wins (time saved, quality gains, new capabilities) to a running log, and turn the log into a monthly impact summary leadership will read. Use when someone mentions saving time or doing something new with AI, wants to set up or add to a wins log, or needs to show AI's ROI or impact to their boss.
license: CC-BY-4.0 (credit Neilda Pacquing Gagné, github.com/Neilda/ai-champion-kit)
metadata:
  author: Neilda Pacquing Gagné
  source: https://github.com/Neilda/ai-champion-kit
---

# Win Tracker

Log AI wins as they happen, and turn the log into an impact summary leadership actually reads. Two jobs: **capture** (fast, in the moment) and **report** (monthly, exec-ready).

## Why this exists

AI champions lose the budget conversation not because the value isn't real but because it was never written down. Wins evaporate: "AI saves us a bunch of time" convinces no one, while "37 hours in March, here are the top three with receipts" changes decisions. The log only works if capture is nearly effortless and the numbers survive a skeptical CFO — so this skill is fast on intake and conservative on math.

## The log

Default home: `ai-wins-log.md`, a markdown table that's portable, tool-agnostic, and theirs. Create it as a file when file tools are available; otherwise give it to them in a code block to save, and ask them to paste it back in when logging the next win. On first use, create it with this structure:

```markdown
# AI Wins Log
| Date | Win | How (tool/approach) | Time before → after | Frequency | Who benefits | Hours/month | Measured or estimated | Notes/evidence |
|------|-----|--------------------|--------------------|-----------|--------------|------------|----------------------|----------------|
```

Beyond time savings, wins also include: quality improvements (fewer errors, better first drafts), speed-to-outcome (proposal out in 1 day instead of 5), and new capabilities (things that simply didn't happen before). Log these with their own evidence even when hours are hard to pin — the "we could never do this before" wins are often the most persuasive.

**If a database tool (Notion, Airtable, a shared sheet) is connected**, offer once to keep the log there instead, with the same fields; some champions want a shared team view. The markdown file stays the default because it works everywhere and survives losing access to any one tool.

## Capturing a win

Keep it under a minute of the user's time. From whatever they say ("that just saved me two hours"), fill what you can, then ask only the gaps — usually: what was the task, how long did it take before, how often does it recur, does anyone else do it too?

Rules that keep the log credible:

- **Measured vs. estimated, always marked.** "Timed it: 45 min → 10 min" is measured. "Feels like half the time" is estimated. Both are loggable; only the label keeps the report honest.
- **Conservative by default.** When the user gives a range ("saves me 2, maybe 3 hours"), log the low end. When frequency is "weekly-ish," compute at the lower plausible rate. Every inflated number in the log is a landmine in a leadership meeting; the report's power comes from being *under*-claimed.
- **Hours/month math shown, not asserted**: (time before − time after) × occurrences/month × people doing it. Annualize at 11 months, not 12 — vacations and ramp are real, and the discount signals rigor.
- **One line of evidence** if it exists: a link, a filename, "measured over 6 weeks," who else saw it. Evidence is what separates a log from a wish list.

After logging, read back the entry in one line ("Logged: claims triage, ~11 hrs/month, measured") and note the running monthly total. That total is the habit's reward — it's why people keep logging.

## The monthly impact summary

When asked for a report (or when a month's worth of wins exists and the user seems ready), generate `ai-impact-summary-<month>.md`, written so the champion can forward it to leadership *unedited*:

```markdown
# AI Impact Summary — [Month Year]
**[N] hours/month saved** ([measured portion] measured, [rest] estimated)
**≈ $[X]/month** at $[rate]/hr blended — state the rate used
**[N] wins logged · [N] people benefiting**

## Top 3 wins
[Each: one short paragraph — task, before → after, who, evidence.
Written as stories, not rows. Lead with the most verifiable, not the biggest.]

## Trend
[One or two sentences: wins and hours vs. last month, new people logging,
what kind of wins are growing.]

## What would unlock more
[1-3 specific asks: access, licenses, a data connection, an hour of IT time.
Each tied to a win pattern already in the log — "we saved X on Y manually;
connecting Z would remove the remaining copy-paste."]
```

Craft rules: use a blended hourly rate the org would accept (ask once, store in the log header; if unknown, suggest a conservative default and label it). Never total measured and estimated hours into one unlabeled number. If the month is thin, say so plainly — a two-win honest month builds more trust than padding. The "asks" section is the entire point of the document: the summary exists to convert proof into resources.

## Composing with other skills

With the maturity-check skill, the log is evidence for stage placement (stage claims need routine, and the log *is* the routine). A month of wins at "built a tool someone else uses" is a stage-5 receipt.
