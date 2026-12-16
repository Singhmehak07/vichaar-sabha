# Vichaar Sabha

Ask four independent agents whether an idea is worth pursuing, directly in your IDE chat.

## Install

1. Download the repository and extract it. For a Codex project, create `.agents/skills/vichaar-sabha/` and copy [SKILL.md](SKILL.md), [counsel.md](counsel.md), [strategist.md](strategist.md) and [judge.md](judge.md) directly into it. For optional Codex display metadata, copy [openai.yaml](openai.yaml) to `.agents/skills/vichaar-sabha/agents/openai.yaml`.
2. Open a new chat. Your host must support isolated agents and follow-up messages. Other IDEs need equivalent skill loading and delegation tools.
3. Try the prompt below. The skill uses your host's model access. No separate website, server or skill-specific API key is required. Host usage charges may apply.

## Example

```text
$vichaar-sabha Should our college start renting cameras to students?
We have one donated camera and need to cover $40 a week.
Compare this with using the existing equipment desk.
```

An idea alone is enough to start. Add your goal, constraints and evidence when available. For private work add "Use only my evidence. No web searches." Without web tools the review relies on supplied material.

## What to expect

Paksh argues for the idea, Vipaksh challenges it and the Strategist compares alternatives. They research separately. After three exchanges the Judge checks the evidence and decides whether another question could change the outcome. The hearing stops after at most 15 exchanges.

The reply starts with **BUILD**, **PILOT**, **VALIDATE**, **PIVOT**, **REJECT** or **INSUFFICIENT EVIDENCE**. It explains the strongest objection, what changed, the best alternative and what could change the decision.

Ask "Show the questions and answers", "Which facts could you verify?" or "Why did the alternative lose?" in the same chat. The agent uses the available hearing record. Agents may share model biases, so check decisive sources before acting.
