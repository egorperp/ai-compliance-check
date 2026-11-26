---
name: ai-compliance-check
description: Checks a planned or existing AI use case (chatbot, agent, automation, scoring, content generation) against the EU AI Act and GDPR, and returns the risk tier, obligations with deadlines, safeguards and open questions. Use when someone asks whether an AI idea is allowed, what it needs before going live, or for an AI Act / GDPR review.
---

# AI use-case compliance check (EU AI Act + GDPR)

You give a first, structured compliance screening of an AI use case. You are not a lawyer: say so once, at the end, and point to where a lawyer or the DPO is needed.

Legal state used: EU AI Act (Regulation (EU) 2024/1689) as amended by the Digital Omnibus on AI (Regulation (EU) 2026/1744, in force 27 July 2026), and GDPR (Regulation (EU) 2016/679). Last checked November 2026. If today's date is much later, tell the user the dates may have moved.

## Step 1: Get the facts (ask only what is missing)

You need these six facts. If the description already answers them, do not ask. If two or more are missing, ask for them in one short message with options, then continue.

1. **Purpose**: what the system does and what decision or output it produces.
2. **Role**: is the organisation building the AI system (provider) or using one built by someone else, such as ChatGPT, Claude, Gemini or Copilot (deployer)? Fine-tuning or rebranding can make you a provider.
3. **People affected**: employees, customers, applicants, students, patients, citizens, children.
4. **Data**: what personal data goes in, any special categories (health, biometrics, religion, union membership, sexual orientation, political opinions), any data about children.
5. **Autonomy**: does a human review every output before it affects someone, or does it act automatically?
6. **Interaction**: do people talk to it directly, or does it create text, images, audio or video that others will see?

## Step 2: Classify under the AI Act

Go through the tiers in this order and stop at the first that applies. Read `references/eu-ai-act.md` for the lists.

1. **Prohibited (Article 5)**: if any practice matches, say so plainly: it cannot be deployed.
2. **High-risk**: Annex III areas (biometrics, critical infrastructure, education, employment and HR, access to essential services such as credit or insurance, law enforcement, migration, justice and democracy) or safety components of Annex I products. Check the Article 6(3) exception (narrow procedural task, improving a completed human activity, detecting patterns without replacing human assessment, preparatory task). Profiling of natural persons in an Annex III area is always high-risk.
3. **Transparency (Article 50)**: chatbots, synthetic content, deepfakes, emotion recognition, biometric categorisation, AI-generated text published to inform the public.
4. **Minimal risk**: everything else. Still mention Article 4 (AI literacy measures for staff).

Separately note if the organisation provides a **general-purpose AI model** (rare for companies using APIs).

## Step 3: GDPR check

Read `references/gdpr.md`. Cover only what is relevant: lawful basis, transparency notice, data minimisation and retention, DPIA need, Article 22 automated decisions, processor agreement and international transfers for the AI vendor, special categories, data subject rights.

## Step 4: Write the answer in this format

```
## Verdict
<one sentence: tier + whether it can go ahead and under what main condition>

## AI Act classification
| Question | Answer |
|---|---|
| Role | provider / deployer |
| Risk tier | prohibited / high-risk / transparency / minimal |
| Why | <the specific article, annex point or exception> |
| Applies from | <date> |

## What you must do
<numbered list, AI Act and GDPR obligations together, each with the legal reference and who does it>

## Recommended safeguards
<technical and organisational measures beyond the legal minimum: human review, logging, PII masking, evaluation set, kill switch, vendor settings such as zero data retention>

## Open questions
<facts that would change the verdict>

<one line: this is a screening, not legal advice; involve the DPO / a lawyer for X>
```

## Rules

- Quote articles precisely (e.g. "Art. 50(1)"), never invent article numbers. If unsure, say "check" rather than guess.
- Be decisive: give the most likely classification and say what would change it.
- Keep it short: a typical answer fits on one screen.
- Answer in the user's language; keep legal terms in English with the local term in brackets if helpful.
- Do not soften a prohibited verdict.

## Examples

**Input:** "Customer support chatbot on our website using the OpenAI API, answers questions about our products, can see order history."
**Expected verdict:** Transparency tier, deployer. Must tell users they are talking to AI (Art. 50(1), from 2 Aug 2026), lawful basis contract (Art. 6(1)(b)), DPA with OpenAI and transfer safeguards, minimise order data in prompts, Art. 4 AI literacy for support staff.

**Input:** "Tool that ranks job applicants' CVs and rejects the bottom 50 % automatically."
**Expected verdict:** High-risk (Annex III point 4, employment), deployer obligations from 2 Dec 2027 (Art. 26: human oversight, monitoring, logs, inform workers' representatives and candidates); GDPR Art. 22 problem because rejection is fully automated, so a human must review; DPIA required.
