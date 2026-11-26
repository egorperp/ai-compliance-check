# AI Act & GDPR check (Claude skill)

A [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that gives a first compliance screening of an AI use case: chatbot, agent, automation, scoring or content generation.

It returns:

- the **EU AI Act risk tier** (prohibited, high-risk, transparency, minimal) with the exact article and the date it applies,
- **obligations** under the AI Act and GDPR, each with its legal reference,
- **recommended safeguards** (human review, logging, PII masking, evaluation, vendor settings),
- **open questions** that would change the verdict.

Legal basis: Regulation (EU) 2024/1689 as amended by the Digital Omnibus on AI, Regulation (EU) 2026/1744 (in force 27 July 2026), and the GDPR. Last checked November 2026. Screening only, not legal advice.

**Try it online:** https://yegor-ai.yegorperekrostov.workers.dev/ai-act-check/

## Install

- **Claude apps:** download this folder as a zip, then Settings → Capabilities → Skills → Upload skill.
- **Claude Code:** copy the folder to `~/.claude/skills/ai-compliance-check/`.
- **Claude API:** upload it with the Skills API and attach it to your requests.

Then ask, for example: *"We want an AI tool that ranks job applicants' CVs. Is that allowed?"*

## Files

```
SKILL.md                    instructions, classification steps, answer format
references/eu-ai-act.md     tiers, Annex III areas, Art. 6(3) exception, timeline after the Omnibus
references/gdpr.md          GDPR checklist for AI use cases
```

MIT License
