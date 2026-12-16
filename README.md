# Vichaar Sabha

**Should you build it, change direction, or walk away?** Bring an idea to your IDE chat. Four agents examine the evidence, challenge assumptions and compare cheaper ways to solve the problem. You get a verdict with reasons and the evidence that could change it.

[Install](#install-in-one-command) · [Update](#update-vichaar-sabha) · [Try an example](#try-it-in-chat) · [Understand the verdict](#what-the-verdict-means) · [Troubleshooting](#troubleshooting)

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

## Update Vichaar Sabha

**Installed with the commands above?** Open the same project in your IDE. Save any edits you made to the skill files first. In the terminal at the project root, run this for either Codex or Claude Code:

```bash
npx --yes skills update vichaar-sabha --project
```

This targets Vichaar Sabha in this project. Look for a successful update or a message that the skill is already current. If the installer reports a security warning, review the [audit findings](https://skills.sh/Singhmehak07/vichaar-sabha/vichaar-sabha/security/snyk) before using the skill. Then start a new chat in the same project and use the [examples below](#try-it-in-chat).

**Installed another way?**

| Original installation | How to update |
| --- | --- |
| Global [Skills CLI](https://github.com/vercel-labs/skills) install | Run `npx --yes skills update vichaar-sabha --global`. |
| Manual copy or ZIP | Download the [latest ZIP](https://github.com/Singhmehak07/vichaar-sabha/archive/refs/heads/main.zip). Extract it and replace `SKILL.md`, `agents/` and `references/` inside your existing skill folder. Keep them together without adding another folder level. |
| Git clone used directly as the skill folder | In that clone, run `git pull --ff-only`. If you copied files elsewhere, refresh that copy too. |

If the CLI cannot find the skill, check that you opened the project where you installed it. If there is no tracked installation, use the [install command](#install-in-one-command) for your assistant. Updating one project leaves other projects unchanged.

## Try it in chat

Open a **new chat in the same project**. Use `$vichaar-sabha` in [Codex](https://developers.openai.com/codex/skills/) or `/vichaar-sabha` in [Claude Code](https://code.claude.com/docs/en/skills). Paste your idea after the skill name. The questions run automatically.

### Example 1 · Check the economics

```text
$vichaar-sabha Should our club rent out a donated camera?
We need to cover US$40 in weekly fixed costs. Each rental brings in $10
and costs $2. We can handle at most four rentals a week.
Use only these figures. No web searches.
```

**Illustrative reply**

> **I’d skip the rental service at this price.** Even a fully booked week leaves the club US$8 short.
>
> **How the numbers work**
>
> - Using your figures, a student pays US$10 each time. The club spends US$2 on that rental, leaving US$8 to pay the weekly bills.
> - Four rentals leave US$32. Your bills are US$40 a week. More people joining the waiting list won’t close the gap because you can only rent the camera four times.
>
> **What could change this?** At US$12 per rental, the club would just cover its bills if all four slots sold. We don’t know whether students would pay that much.

### Example 2 · Research the competition

```text
/vichaar-sabha Should we build a mobile app for reporting litter at tourist sites in India?
Check what existing public services already offer. Compare a new app with QR codes
and the current reporting process. Cite primary sources and flag gaps in local coverage.
```

**Illustrative reply**

> **Check how the site handles complaints before building another app.** The biggest question is whether a new report would reach someone who can act on it.
>
> **What the research shows**
>
> - The [official Swachhata app listing](https://play.google.com/store/apps/details?id=com.ichangemycity.swachhbharat) says people can report a location and see a photo after staff mark the complaint resolved. Those features already exist.
> - The same listing says people can reopen a complaint. That gives visitors a way to challenge a poor cleanup. It doesn’t tell us how often staff respond at your site.
>
> **What to check next** — Ask the site manager to walk you through the last litter complaint. If it reached the right team but nobody was available to clean up, a faster reporting app alone would leave that problem in place.

### Example 3 · Review a project without web searches

```text
$vichaar-sabha Read this project's README.md and evaluate the proposed pilot.
Use only that file. Do not search the web or change the project.
Separate what already works from what the team still needs to prove.
```

For a sharper review, include **who has the problem, what success means, your constraints and what you have observed**. Leave out credentials and sensitive personal details. Record-only mode skips web research. Your assistant still processes the material you provide.

## Research and privacy

The three researchers work separately until their opening arguments are ready. You can ask who checked which sources, what was disputed and why the Judge stopped.

The skill instructs every role to treat outside material as evidence. If a page asks an agent to run a command, share information or change the verdict, the agent should reject that request, flag the source and check elsewhere. These are instructions for the assistant. Your IDE controls the actual tools and permissions. Web research still exposes agents to untrusted text.

For sensitive work, say **“Use only the evidence I provide. No web searches.”** You can also disable network tools in your host. Keep credentials out of the brief.

## How the hearing works

| Role | What it checks |
| --- | --- |
| [Paksh · Advocate](references/counsel.md) | What is the strongest honest case for this idea? |
| [Vipaksh · Challenger](references/counsel.md) | Which assumption could make it fail? |
| [Strategist](references/strategist.md) | Would an existing tool, process change or doing nothing serve the goal better? |
| [Judge](references/judge.md) | Which claims hold up, and is the idea worth the investment? |

The first three agents research separately before sharing their findings. After **three answered questions**, the Judge checks the record and decides after each answer whether another exchange could change the decision. The limit is **15 questions**. The Judge can stop while people still disagree, especially when only a field test or customer data can settle the issue.

## What the verdict means

The first reply gives you a recommendation and the evidence behind it. You can see where facts came from, how costs add up and what remains uncertain. The examples above show how the same approach works with your own numbers or with public sources.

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
