# Vichaar Sabha

**Should you build it, change direction, or walk away?** Bring an idea to your IDE chat. Four agents examine the evidence, challenge assumptions and compare cheaper ways to solve the problem. You get a verdict with reasons and the evidence that could change it.

[Install](#install-in-one-command) · [Try an example](#try-it-in-chat) · [Understand the verdict](#what-the-verdict-means) · [Troubleshooting](#troubleshooting)

## Install in one command

Open the project where you want to use the skill. In your IDE's **terminal**, run **one** command for your AI assistant. These commands use [Node.js and npx](https://nodejs.org/en/download), Git and the [Skills CLI](https://github.com/vercel-labs/skills). They install from this GitHub repository into the current project.

### Codex

```bash
npx --yes skills add Singhmehak07/vichaar-sabha --agent codex --yes
```

### Claude Code

```bash
npx --yes skills add Singhmehak07/vichaar-sabha --agent claude-code --yes
```

### Other assistants

Use the interactive installer and select your assistant if listed.

```bash
npx skills add Singhmehak07/vichaar-sabha
```

**Check compatibility.** Your assistant must be able to launch separate agents with clean contexts and resume each one for follow-up questions. Installing the files alone cannot add those capabilities. If the assistant cannot run the hearing, the skill asks it to explain the limitation. Web access is optional.

The skill uses your assistant's existing model access. No separate server, app or API key is required. Multiple agents and web searches can increase usage charges.

## Try it in chat

Open a **new chat in the same project**. Use `$vichaar-sabha` in [Codex](https://developers.openai.com/codex/skills/) or `/vichaar-sabha` in [Claude Code](https://code.claude.com/docs/en/skills). Paste your idea after the skill name. The questions run automatically.

### Example 1 · Check the economics

```text
$vichaar-sabha Should our club rent out a donated camera?
We need to cover $40 in weekly fixed costs. Each rental brings in $10
and costs $2. We can handle at most four rentals a week.
Use only these figures. No web searches.
```

**Illustrative reply**

> **I’d skip the rental service at this price.** Even if every slot sells, four rentals contribute 4 × ($10 − $2) = $32. That leaves an $8 weekly shortfall.
>
> At four completed rentals, you need at least $12 each to break even. Whether anyone will pay that price remains unknown.

### Example 2 · Research the competition

```text
/vichaar-sabha Should we build a mobile app for reporting litter at tourist sites in India?
Check what existing public services already offer. Compare a new app with QR codes
and the current reporting process. Cite primary sources and flag gaps in local coverage.
```

### Example 3 · Review a project without web searches

```text
$vichaar-sabha Read this project's README.md and evaluate the proposed pilot.
Use only that file. Do not search the web or change the project.
Separate what already works from what the team still needs to prove.
```

For a sharper review, include **who has the problem, what success means, your constraints and what you have observed**. Leave out credentials and sensitive personal details. Record-only mode skips web research. Your assistant still processes the material you provide.

## How the hearing works

| Role | What it checks |
| --- | --- |
| [Paksh · Advocate](references/counsel.md) | What is the strongest honest case for this idea? |
| [Vipaksh · Challenger](references/counsel.md) | Which assumption could make it fail? |
| [Strategist](references/strategist.md) | Would an existing tool, process change or doing nothing serve the goal better? |
| [Judge](references/judge.md) | Which claims hold up, and is the idea worth the investment? |

The first three agents research separately before sharing their findings. After **three answered questions**, the Judge checks the record and decides after each answer whether another exchange could change the decision. The limit is **15 questions**. The Judge can stop while people still disagree, especially when only a field test or customer data can settle the issue.

## What the verdict means

You get a short answer in everyday language. It explains what to do, why, and one practical next step when useful. Ask for the full debate or evidence if you want more detail.

For example, a question about using a browser to sense movement through Wi-Fi might get this reply:

> **I’d skip the browser app.** A normal browser can’t read the detailed Wi-Fi signals this approach needs. If your goal is to turn on the lights when someone enters a room, a simple motion sensor is an easier option.

The Judge uses six decisions behind the scenes.

| Verdict | What to do |
| --- | --- |
| **BUILD** | Invest within the scope supported by the evidence. |
| **PILOT** | Run a limited implementation with clear stopping conditions. |
| **VALIDATE** | Pause development and resolve a specific uncertainty through research. |
| **PIVOT** | Reconsider the approach. A better-supported alternative deserves investigation. |
| **REJECT** | Drop the proposal under the stated constraints. |
| **INSUFFICIENT EVIDENCE** | Hold off. The record cannot justify investment or a useful test yet. |

**Follow up in the same chat** to inspect the available record without starting another hearing.

- “Show each question, who answered it and which claims changed.”
- “Which facts did the Judge independently verify? Link the original sources.”
- “What is the strongest case for doing nothing?”
- “What evidence would make you reverse the verdict?”

Agents can share biases or misread sources. Check decisive evidence before committing resources.

## Troubleshooting

- **Terminal cannot find npx or Git.** Install [Node.js](https://nodejs.org/en/download) and [Git](https://git-scm.com/downloads), then reopen the terminal.
- **Skill missing from chat.** Check that you opened the project where you ran the command. Look for `.agents/skills/vichaar-sabha/SKILL.md` in Codex or `.claude/skills/vichaar-sabha/SKILL.md` in Claude Code. Start a fresh session.
- **No independent agents.** Check the assistant's delegation permissions and support for resuming agents. A single chat playing four roles cannot provide isolated research.
- **No web access.** Supply excerpts or project files and ask for a record-only review. External claims may remain unverified.

### Manual installation

[Download the ZIP](https://github.com/Singhmehak07/vichaar-sabha/archive/refs/heads/main.zip), extract it and rename the extracted folder to `vichaar-sabha`. Place it under your project's `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. Keep [SKILL.md](SKILL.md), [agents/](agents/) and [references/](references/) together, with no extra folder between `vichaar-sabha` and `SKILL.md`.
