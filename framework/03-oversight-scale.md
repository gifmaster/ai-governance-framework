# 3. The AI Oversight Scale

The EU AI Act asks **what an AI system is used for**. That decides its risk tier. But two systems with the same risk tier can be very different in practice: one drafts a suggestion that a person reads and rewrites, the other acts on its own a thousand times a day.

The AI Oversight Scale adds the second question: **how much does the AI act on its own?**

## The five levels

| Level | Name | Who decides | Human role | Example |
|---|---|---|---|---|
| 1 | **Human-Only** | A person | Does the work | Manager writes a performance review without any AI |
| 2 | **AI-Assisted** | A person | Uses AI as a source, writes the result themselves | Employee asks a chatbot for ideas, then writes the email |
| 3 | **AI-Collaborative** | A person, on an AI proposal | Reviews **every** output before it takes effect | AI drafts a customer reply, an agent edits and sends it |
| 4 | **AI-Embedded** | The AI, inside set limits | Reviews **samples and exceptions** | AI routes incoming invoices, staff check flagged ones |
| 5 | **AI-Driven** | The AI | Sets the limits and **monitors outcomes** | AI agent adjusts prices or books resources by itself |

The level is a property of **how the AI is used**, not of the tool. The same language model can be level 2 in one team and level 4 in another.

### Controls that come with each level

| Control | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| Listed in the AI register | ✓ | ✓ | ✓ | ✓ |
| Users trained on limits of the tool | ✓ | ✓ | ✓ | ✓ |
| Named human reviewer for outputs | | ✓ | ✓ | ✓ |
| Logging of AI outputs and human decisions | | ✓ | ✓ | ✓ |
| Defined limits the AI may not cross | | | ✓ | ✓ |
| Tool and data access limited to what the task needs | | | ✓ | ✓ |
| Written list of approval points for actions that cannot be undone | | | ✓ | ✓ |
| Usage and cost limits (budget, rate limit) | | | ✓ | ✓ |
| Sampling and exception review, with a set frequency | | | ✓ | ✓ |
| Stop switch and fallback to manual process | | | ✓ | ✓ |
| Outcome monitoring with alert thresholds | | | | ✓ |
| Council approval before go-live | | | | ✓ |

For AI agents that use tools and act on systems, see [agent-level controls](../docs/agent-level-controls.md), which maps these controls to the AI Act, GDPR, NIS2 and DORA.

## Governance intensity

Put the two questions together and you get the **governance intensity** of a use case. It decides the internal process: how much you document, who approves and how often you review. It never removes a [legal duty](#legal-duties-do-not-depend-on-intensity).

| Risk tier ↓ / Oversight level → | 2 AI-Assisted | 3 AI-Collaborative | 4 AI-Embedded | 5 AI-Driven |
|---|---|---|---|---|
| **Minimal** | Light | Light | Standard | Enhanced |
| **Transparency** (Art. 50) | Light + disclosure | Standard + disclosure | Standard + disclosure | Enhanced + disclosure |
| **High risk** | Enhanced | Enhanced | Strict | **Redesign** |
| **Prohibited** | **Stop** | **Stop** | **Stop** | **Stop** |

- **Light.** Register entry, AI literacy, follow the AI policy. No formal approval.
- **Standard.** Intake form, risk classification on record, use case owner named, approval by the AI governance lead.
- **Enhanced.** Everything in Standard, plus a written assessment (DPIA where personal data is involved), council approval and a review at least every 12 months.
- **Strict.** Everything in Enhanced, plus reviews at least every 6 months.
- **Redesign.** A high-risk system needs effective human oversight (Art. 14 and Art. 26(2)), which is very hard to show when the AI acts on its own. This framework therefore treats a high-risk use case at level 5 as a design problem: lower the oversight level before going further.
- **Stop.** Prohibited under Art. 5. Do not use.

## Legal duties do not depend on intensity

The law attaches duties to what the system is used for and who you are, not to how much it acts on its own. Record these separately from the intensity:

- **High risk.** Every deployer obligation in Art. 26 applies at any oversight level, including when a person reviews every output.
- **Fundamental rights impact assessment.** Required where Art. 27(1) applies: bodies governed by public law and private providers of public services for Annex III systems (except point 2), and any deployer using a system for credit scoring or for life and health insurance pricing (points 5(b) and 5(c)).
- **Transparency.** A use case can be high risk and also carry an Art. 50 duty, for example emotion recognition. Record both.
- **Personal data.** A DPIA is required when GDPR Art. 35 says so, whatever the intensity.
- **Systems already in use.** A high-risk system placed on the market or put into service before the Chapter III date (2 December 2027 for Annex III, 2 August 2028 for Annex I) is covered only if its design changes significantly from that date (Art. 111(2), as amended by Regulation (EU) 2026/1744). Systems intended for public authorities must comply by 2 August 2030. Confirm this with legal before relying on it.

Use the [EU AI Act Risk Check](https://ai-act-risk-check.streamlit.app) to find the risk tier, and the [use case intake template](../templates/use-case-intake.md) to record the oversight level. The [AI Use Case Register](https://ai-use-case-register.streamlit.app) calculates the intensity for you and flags entries where the recorded intensity is wrong.
