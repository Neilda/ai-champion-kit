# The Ladder: Stages, Diagnostics, and Playbooks

Seven stages on the path to AI-native, plus the agent horizon. For each: what it looks like, diagnostic questions (personal and org), the playbook to reach the *next* stage, and the failure mode of that transition.

Personal and org tracks use the same stages but different evidence. A person can be at stage 5 inside a stage 2 org (building mini apps on their own account) — score the tracks independently.

---

## Stage 1 — Rolled out

**Looks like:** AI tools are available. Licenses exist, a policy may exist, someone announced it. Usage is sparse and experimental.

**Personal diagnostics:** Do you have access to a capable AI tool? Have you used it this month?
**Org diagnostics:** Is there sanctioned access (not shadow use of personal accounts)? Does anyone own the rollout? Is there a usage policy people can actually find?

**Playbook to stage 2 (habit):**
- Pick 3 recurring tasks you already do weekly (drafting, summarizing, prep) and route them through AI for two weeks straight — the habit forms on *existing* work, not invented experiments
- Put AI where the work is: pinned tab, desktop app, keyboard shortcut
- For orgs: find the 5 people using it most and make them visible; usage spreads socially, not by memo

**Transition failure mode:** the "week two cliff" — novelty fades, people revert. The cure is attaching AI to tasks that recur on their own, so the trigger is the calendar, not motivation.

---

## Stage 2 — Daily habit

**Looks like:** Chat is routine. People reach for AI before reaching for a colleague or a search engine. Output is text: answers, drafts, summaries.

**Personal diagnostics:** Did you use AI yesterday? For what, specifically? What's a task you now *never* do manually?
**Org diagnostics:** In a normal meeting, does AI-assisted work come up without prompting? What % of the team touched an AI tool this week (honest guess)?

**Playbook to stage 3 (building in chat):**
- Next time you'd make a spreadsheet or slide to explain something, ask AI to build it as an interactive artifact instead — a calculator, a comparison table, a small dashboard
- Rework one recurring deliverable (status report, client one-pager) as a generated, reusable format
- Share one built thing with one colleague and watch what they ask for — that's your next build

**Transition failure mode:** not knowing it's possible. Most stage 2 users have never seen AI produce anything but text. One demo usually breaks this; seek out one "whoa" example in your own domain.

---

## Stage 3 — Building in chat

**Looks like:** People create interactive tools, mini-dashboards, and working documents inside the chat. AI output starts being *used* by others, not just read.

**Personal diagnostics:** What have you built (not written) with AI in the last two weeks? Did anyone else use it?
**Org diagnostics:** Are built artifacts circulating (shared links, team tools)? Or is everyone's usage private?

**Playbook to stage 4 (connected to data):**
- Inventory the copy-paste tax: every time you paste company data into a chat, note it for a week — that list is the business case for connection
- Learn what governed connection looks like (e.g., MCP-style connectors: one monitored gateway rather than data pasted everywhere) so you can propose it credibly
- Personal track: connect what you legitimately can — your calendar, email, notes — and build the muscle on your own data
- Org track: bring IT the inventory + one specific, low-risk, high-value connection request. Ask for a pilot, not a policy change.

**Transition failure mode:** treating IT as a gate to sneak past instead of a partner to recruit. Shadow connections get discovered, trust burns, and the whole program gets set back a year. The copy-paste inventory is also a *security* argument — governed connection is safer than the pasting that's already happening.

---

## Stage 4 — Connected to data

**Looks like:** AI can reach internal data through governed, monitored connections. Questions about company data get grounded answers. The copy-paste tax drops.

**Personal diagnostics:** When you ask AI about your own work data (docs, tickets, CRM), does it answer from live sources or from what you paste?
**Org diagnostics:** Is there a sanctioned gateway with access controls and logging? Who approves a new connection, and how long does that take?

**Playbook to stage 5 (mini apps):**
- Find the workflow your team does weekly that involves the same 4 steps every time — that's your first mini app
- Build it shaped around how the team *actually* works (their vocabulary, their edge cases), not a generic template
- Ship embarrassingly small: one workflow, one team, one week. Iterate from real use
- Nominate a second builder — one builder is a hobby, two is a capability

**Transition failure mode:** building for an imagined user. Mini apps succeed when they encode a real team's real workflow; they die when they're a solution looking for a problem. Build for a workflow you personally witness weekly.

---

## Stage 5 — Mini apps

**Looks like:** Small, purpose-built tools exist, shaped around real workflows. Non-engineers are building. Tools live close to the team that uses them.

**Personal diagnostics:** Have you built something with a UI or repeatable structure that a teammate used without you present?
**Org diagnostics:** How many home-built tools are in weekly use? Built by how many different people?

**Playbook to stage 6 (live systems):**
- Take the mini app people like most and connect it to the live source it currently fakes (the CSV someone exports weekly → the actual system)
- This is the stage to formalize: credentials, access scopes, a named owner per tool
- Agree with IT on a lightweight review path for tools that touch production data — a 2-page checklist, not a committee

**Transition failure mode:** the credentials wall. Live connections need auth, scopes, and someone accountable. Champions who show up with an owner, a scope list, and a rollback plan get approved; champions who show up with enthusiasm get queued.

---

## Stage 6 — Live systems

**Looks like:** Built tools pull live company data. The line between "AI experiment" and "internal software" is blurring. Real decisions get made from these tools.

**Personal diagnostics:** Does something you built read from (or write to) a production system? Who notices when it breaks?
**Org diagnostics:** Are AI-built tools in the flow of real operations? Is there monitoring? Has one survived its builder going on vacation?

**Playbook to stage 7 (relied upon):**
- Pick the tool with the most organic pull and make it boring: hosting, uptime expectations, a second person who can fix it
- Write the one-page runbook: what it does, what it touches, what to do when it misbehaves
- Get it an official home (internal tools list, bookmark, intranet tile) — reliance requires findability
- Measure and publish its usage; "12 people use this every Monday" is how a throwaway earns a budget line

**Transition failure mode:** the hero dependency. If it only runs because one person babysits it, it's not infrastructure — it's a performance. The transition *is* the de-heroing: docs, a backup human, and honest uptime expectations.

---

## Stage 7 — Relied upon

**Looks like:** Something AI-built is infrastructure. A team's Monday doesn't work without it. It has an owner, expectations, and a lifecycle.

**Personal diagnostics:** If your built tool vanished tonight, would anyone's tomorrow visibly break?
**Org diagnostics:** Do AI-built tools appear in real process docs? Do new hires get onboarded onto them?

**Playbook toward agents:**
- Identify the workflows in your relied-upon tools that are *review-shaped*: a human checks and clicks approve on work that's right 95% of the time — those are agent candidates
- Start with agents that draft and propose, humans approve; widen autonomy only with a track record
- Define the escalation contract first: what the agent must hand back to a human, always
- Org track: governance conversation *before* the first agent, not after the first incident

**Transition failure mode:** rushing autonomy for its own sake. Agents inherit every weakness of the stages below — bad data connections, unowned tools, missing governance. An org that skipped honest work at stages 4-6 will have its agent problems at stage 8, with higher stakes.

---

## The horizon — Agents

Delegated, autonomous work: AI that carries out multi-step tasks, checks its own output, and escalates when unsure. Not a stage to claim — a direction the whole ladder points. The honest test of agent-readiness is not "can we deploy an agent?" but "would we notice within an hour if it went wrong, and would we know who owns the response?"

---

## Scoring guardrails

- **Routine, not touched-once.** A stage is reached when its behavior is weekly-or-better routine. "I tried that once" scores the stage below.
- **Evidence over enthusiasm.** Every score needs one concrete, recent example. No example → score lower and say so.
- **Independent tracks.** Personal and org scores move separately. Most coaching value is in the gap.
- **When between stages**, report "solid N, reaching for N+1" rather than inflating to N+1.
