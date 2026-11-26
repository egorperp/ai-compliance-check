# GDPR checklist for AI use cases

| Topic | What to check | Reference |
|---|---|---|
| Lawful basis | Contract, legitimate interest (with balancing test), consent, legal obligation. Training or improving models on customer data usually needs its own basis. | Art. 6 |
| Special categories | Health, biometrics, religion, political opinions, union membership, sex life, ethnicity need an Art. 9(2) condition, usually explicit consent. | Art. 9 |
| Transparency | Privacy notice must say AI is used, for what, and who the vendors are. | Art. 13, 14 |
| Minimisation | Send the model only what it needs; mask names, e-mails, phone numbers, IBANs where possible. | Art. 5(1)(c) |
| Storage limitation | Retention period for prompts, outputs and logs; check the vendor's retention and zero-data-retention options. | Art. 5(1)(e) |
| Accuracy | LLMs can produce wrong statements about people; correction process needed. | Art. 5(1)(d), 16 |
| Automated decisions | A decision with legal or similarly significant effect based solely on automated processing needs an exception and safeguards: human intervention, right to contest, explanation. | Art. 22 |
| DPIA | Required when processing is likely high risk: systematic evaluation or profiling, large-scale special categories, new technologies with high risk, monitoring employees. Most high-risk AI Act systems need one. | Art. 35 |
| Processor agreement | Data processing agreement with the AI vendor (OpenAI, Anthropic, Google, Microsoft); check sub-processors. | Art. 28 |
| International transfers | Vendor outside the EEA: EU-US Data Privacy Framework certification, SCCs, or EU data residency. | Art. 44 to 49 |
| Security | Access control, encryption, logging, prompt-injection protection for agents that can act. | Art. 32 |
| Data subject rights | Access, deletion, objection must work for data in prompts, logs and any vector database. | Art. 15 to 21 |
| Children | Extra care, consent rules for information society services (age set nationally, 15 in Slovenia). | Art. 8 |
| Employees | Monitoring or evaluating staff with AI: proportionality, information, often works council or union involvement. | Art. 88 + national law |

Slovenian context: the supervisory authority is the Informacijski pooblaščenec (IP RS); national law is ZVOP-2.
