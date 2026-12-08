# AI Champion Kit

Six free Claude skills for the person who got voluntold to "figure out AI" for their team.

You don't need to be technical. Each skill is a set of instructions Claude follows, so once it's installed you just talk to Claude normally and it knows how to help with that job.

## What's in the kit

Use them in roughly this order. Each one hands off to the next.

| Skill | What it does | Try saying |
|---|---|---|
| **opportunity-finder** | Walks through your actual week (or a colleague's) and ranks what AI could take off the plate. | "Help me find what I could hand to AI in my job." |
| **delegation-brief** | Builds a proper brief with you so AI output stops coming back generic, and teaches the six parts of a good one. | "My prompts keep giving me bland output. Here's one." |
| **mini-app-builder** | Turns a weekly task into a small working tool a teammate can open and use without you. | "I do this every Monday. Can we make a tool for it?" |
| **win-tracker** | Logs time saved as it happens, then writes the monthly impact summary you send your boss. | "That just saved me two hours. Log it." |
| **show-your-work-post** | Writes the short Slack or Teams post that gets colleagues to copy what you did. | "Help me share this with my team." |
| **maturity-check** | Places you and your company on a 7-stage path to AI-native and gives you next month's actions. | "Where are we actually at with AI?" |

New to all this? Start with **opportunity-finder**.

## Install in the Claude app (about 5 minutes)

1. Download the `.zip` for each skill you want: [opportunity-finder](https://github.com/Neilda/ai-champion-kit/raw/main/downloads/opportunity-finder.zip), [delegation-brief](https://github.com/Neilda/ai-champion-kit/raw/main/downloads/delegation-brief.zip), [mini-app-builder](https://github.com/Neilda/ai-champion-kit/raw/main/downloads/mini-app-builder.zip), [win-tracker](https://github.com/Neilda/ai-champion-kit/raw/main/downloads/win-tracker.zip), [show-your-work-post](https://github.com/Neilda/ai-champion-kit/raw/main/downloads/show-your-work-post.zip), [maturity-check](https://github.com/Neilda/ai-champion-kit/raw/main/downloads/maturity-check.zip). Leave them zipped.
2. In Claude (web or desktop), click **Customize** in the left sidebar, then **Skills**.
3. Click **+**, then **Create skill**, then **Upload a skill**, and pick one of the zips. Repeat for each skill.
4. Start a new chat and try one of the phrases in the table above.

Skills only load in chats you start after uploading them.

If the upload doesn't work, check that file creation is turned on: **Settings → Capabilities → Create and edit files** (older layouts call it "Code execution and file creation"). Skills need it.

Menu names in the Claude app change now and then. If a step doesn't match what you see, Anthropic's [help article on skills](https://support.claude.com/en/articles/12512180) has the current steps.

## Install in Claude Code

Copy the folders you want from `skills/` into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project):

```bash
git clone https://github.com/Neilda/ai-champion-kit.git
cp -r ai-champion-kit/skills/* ~/.claude/skills/
```

## Using ChatGPT, Copilot, Gemini or another AI tool

These skills use SKILL.md, an open format that many AI tools now read. There are two ways in.

1. **Your tool supports skills** (for example ChatGPT on some workspace plans, GitHub Copilot, Cursor, Codex or Gemini CLI): install the skill folder the way that tool's docs describe. The files don't need any changes.
2. **It doesn't, or you're not sure:** open the skill's `SKILL.md` in the `skills/` folder, copy everything below the second `---` line, and paste it into the instructions of a Custom GPT, Gemini Gem, Copilot agent or project. Then chat with it normally. For **delegation-brief** and **maturity-check**, also add the file in their `references/` folder, either pasted in or uploaded as a knowledge file.

I've tested these in Claude. They're plain-English instructions, so they should carry over, but two of them lean on features your tool may not have. **mini-app-builder** needs an AI that can build interactive apps (like Claude artifacts or ChatGPT Canvas), and **win-tracker** works best when the AI can create files.

## A few honest notes

- These skills ask questions before they produce anything. That's on purpose. Generic input gets generic output.
- The win tracker and the opportunity finder lean conservative on numbers. Your CFO will thank you.
- Check your company's AI policy before pasting in client or employee data. The skills flag sensitive data when they spot it, but they can't know your rules.

## Get new skills by email

I'm building more of these. [Sign up here](https://neilda.beehiiv.com) and you'll get them when they come out.

## Credit and license

Made by Neilda Pacquing Gagné. [Find me on LinkedIn](https://www.linkedin.com/in/neildapacquing/).

Licensed under [CC BY 4.0](LICENSE). Use it, change it, share it with your team or your clients, even commercially. Just credit me and link back here.
