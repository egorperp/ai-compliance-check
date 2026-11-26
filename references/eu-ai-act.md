# EU AI Act quick reference (as amended by Regulation (EU) 2026/1744)

## Timeline

| Date | What applies |
|---|---|
| 2 Feb 2025 | Prohibitions (Art. 5, original eight), AI literacy (Art. 4) |
| 2 Aug 2025 | General-purpose AI model obligations (Art. 53, 55), governance, penalties |
| 2 Aug 2026 | Transparency obligations (Art. 50); most other provisions |
| 2 Dec 2026 | Two new prohibitions added by the Omnibus; machine-readable marking (Art. 50(2)) for generative systems already on the market before 2 Aug 2026 |
| 2 Dec 2027 | High-risk obligations for Annex III systems (postponed from 2 Aug 2026) |
| 2 Aug 2028 | High-risk obligations for AI in Annex I products (postponed from 2 Aug 2027) |

Art. 4 AI literacy is now a duty of effort: providers and deployers "take measures to support AI literacy" of staff using AI (training, guidelines). It applies to every risk tier.

## Prohibited practices (Art. 5)

1. Subliminal, manipulative or deceptive techniques that materially distort behaviour and cause significant harm.
2. Exploiting vulnerabilities due to age, disability or social or economic situation.
3. Social scoring leading to detrimental or disproportionate treatment.
4. Predicting criminal offences based solely on profiling or personality traits.
5. Untargeted scraping of facial images to build facial recognition databases.
6. Emotion recognition in the workplace and in education (except medical or safety reasons).
7. Biometric categorisation to infer race, political opinions, union membership, religion, sex life or sexual orientation.
8. Real-time remote biometric identification in public spaces for law enforcement (narrow exceptions).
9. (Omnibus, from 2 Dec 2026) AI systems generating non-consensual intimate imagery.
10. (Omnibus, from 2 Dec 2026) AI systems generating child sexual abuse material.

Penalty tier: up to EUR 35 million or 7 % of worldwide turnover.

## High-risk: Annex III areas

1. Biometrics: remote biometric identification, biometric categorisation, emotion recognition (where not prohibited).
2. Critical infrastructure: safety components in digital infrastructure, road traffic, water, gas, heating, electricity.
3. Education and vocational training: admission, evaluating learning outcomes, assessing the level of education, monitoring cheating.
4. Employment and workers management: recruitment and selection (ads targeting, filtering applications, evaluating candidates), decisions on promotion, termination, task allocation based on behaviour or traits, monitoring and evaluating performance.
5. Access to essential private and public services: eligibility for public benefits, creditworthiness and credit scores (except fraud detection), risk assessment and pricing in life and health insurance, emergency call triage.
6. Law enforcement.
7. Migration, asylum and border control.
8. Administration of justice and democratic processes, including influencing elections.

**Art. 6(3) exception**: an Annex III system is not high-risk if it does not pose a significant risk and only (a) performs a narrow procedural task, (b) improves the result of a previously completed human activity, (c) detects decision patterns or deviations without replacing or influencing human assessment without proper review, or (d) performs a preparatory task. Never applies when the system profiles natural persons. The provider must document this assessment.

## High-risk obligations (summary)

Providers: risk management system, data governance, technical documentation, logging, transparency to deployers, human oversight design, accuracy and robustness and cybersecurity, quality management system, conformity assessment, CE marking, EU database registration, post-market monitoring, serious incident reporting.

Deployers (Art. 26): use according to instructions, assign competent human oversight, ensure input data is relevant, monitor and keep logs (at least 6 months), inform workers and their representatives before using it at work, inform affected people when it makes or assists decisions about them, fundamental rights impact assessment for public bodies and some private deployers (credit, insurance) (Art. 27), right to explanation (Art. 86).

## Transparency obligations (Art. 50)

- 50(1) Providers: AI systems that interact with people must be designed so people know they are talking to AI (unless obvious).
- 50(2) Providers: synthetic audio, image, video or text must be marked in a machine-readable way as AI-generated.
- 50(3) Deployers: inform people exposed to emotion recognition or biometric categorisation.
- 50(4) Deployers: disclose deepfakes; disclose AI-generated text published to inform the public on matters of public interest, unless it was human-reviewed with editorial responsibility.

## Provider or deployer?

A deployer becomes a provider if it puts its name or trademark on a high-risk system, makes a substantial modification, or changes the intended purpose so the system becomes high-risk (Art. 25). Building your own app on top of an LLM API makes you the provider of that AI system, while the model vendor is the GPAI model provider.
