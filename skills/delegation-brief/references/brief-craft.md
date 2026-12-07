# Brief Craft: Diagnosis Guide and Examples

## Diagnosing a failed prompt

Match the complaint to the missing element — the mapping is reliable:

| Complaint | Usually missing | The tell |
|-----------|----------------|----------|
| "Generic, could be anyone's" | Context | Prompt names the task but not the company, audience, or situation |
| "Not what I meant" | Goal | Prompt describes an artifact, not a purpose |
| "Right idea, wrong sound" | Examples (+ tone Constraints) | No sample of "good" was given; AI defaulted to its house style |
| "Included stuff we'd never say" | Constraints | No never-list; AI filled gaps with plausible-but-wrong |
| "I have to restructure it every time" | Format | Output shape was left to chance |
| "It confidently made things up" | Success criteria | No instruction for what to do when unsure |
| "It's fine but bland/safe" | Goal + Examples | No stakes ("stop scrolling") and nothing distinctive to imitate |

Diagnose out loud with the element name, quote the evidence from their prompt, then rebuild.

## Before/after examples

### 1. Job posting (the classic)

**Before:** "Write a job posting for a senior software engineer."

**After:**
> **Goal:** A posting that makes senior engineers at big-tech jobs stop scrolling — we lose candidates to comp, so we win on ownership and mission.
> **Context:** We're a 40-person logistics startup; this hire owns our routing engine end to end and reports to the CTO. Candidates are skeptical of startup-speak.
> **Constraints:** No "rockstar/ninja/fast-paced." Must include the salary range ($140-170k); our values and local pay-transparency law both require it. Under 500 words.
> **Example:** Here's the posting that got our best hire: [paste]. That's the voice.
> **Format:** Hook paragraph → what you'll own (bullets) → what we need → what we offer → how to apply.
> **Success criteria:** I'd forward it to a senior engineer friend without cringing. If you're unsure whether a claim about us is true, mark it [CHECK] rather than asserting it.

### 2. Recurring task template (weekly client status email)

**Before:** "Write a status update email for my client."

**After (template — bracketed slots change weekly):**
> **Goal:** Keep the client confident and surface decisions we need — this email is why they don't call a status meeting.
> **Context:** Client is [name], a [industry] company; project is [one-liner]. Main reader is their VP Ops: skims, hates surprises, forwards to her CFO.
> **Constraints:** Under 200 words. Never promise dates engineering hasn't confirmed. Risks stated plainly, no "slight delays."
> **Example:** [Paste one past email the client responded well to.]
> **Format:** Wins this week (2-3 bullets) → In progress → Needs your input (with deadline) → One-line next milestone.
> **This week's raw material:** [paste updates]
> **Success criteria:** She can read it on her phone in 60 seconds and know if anything needs her. Flag anything in my raw material that sounds like a risk I didn't label.

### 3. Analysis task (shows it's not just writing)

**Before:** "Analyze this customer feedback spreadsheet."

**After:**
> **Goal:** Decide which two complaints to fix this quarter — this feeds our planning meeting Thursday.
> **Context:** SaaS product, ~200 responses from churned customers. We suspect onboarding is the real issue but may be wrong.
> **Constraints:** Don't group by the survey's categories — they're bad; re-theme from the raw text. Separate what people *said* from what you *infer*.
> **Format:** Themes ranked by frequency × severity, 3 verbatim quotes each, then a one-paragraph recommendation.
> **Success criteria:** If the data contradicts our onboarding hypothesis, say so directly — that's the most valuable outcome. Note sample-size caveats where themes are under 10 mentions.

## Element craft notes

**Goal** — test: does it say what happens *after* the output exists (reader does X, meeting decides Y)? "For" language, not "about" language.

**Context** — the day-one-colleague test: what would you tell a smart new hire before this task? Company, audience, history, politics. When users say "it should just know," remind them: it's day one, every time — unless you write the context down once, in the brief.

**Constraints** — never-lists punch above their weight; people know exactly what they hate in AI output, and saying it once removes it forever. Capture legal/compliance boundaries here too.

**Examples** — the highest-leverage element per word. Rough real examples beat polished descriptions. For voice, one "sounds like us" sample plus one "never like this" sample is usually sufficient.

**Format** — specify the container (email/slide/table/file) and what consumes it next. Recurring tasks: make format the fixed skeleton and mark the variable slots.

**Success criteria** — two halves: how the human judges it, and what the AI does when unsure (ask / flag / offer options). The second half is what separates delegation from gambling; it's also the least intuitive element for beginners, so name it explicitly.

## Right-sizing guide

- **Throwaway task** (one email, quick summary): Goal + one line of context. Teaching over-briefing kills adoption.
- **Matters-once task** (important doc, analysis): all six, written fast, ~10 lines.
- **Recurring task**: full template with change-slots, saved somewhere they'll find it. This is where the skill pays compounding returns — and the natural moment to mention that saved briefs are how teams build shared AI capability.
