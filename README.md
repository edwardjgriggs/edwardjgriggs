# Edward Griggs

**Systems Administrator · Microsoft 365 & Identity Security · Detection Engineering**

[Portfolio](https://edwardgriggs.com) · [LinkedIn](https://linkedin.com/in/edward-griggs/) · [Email](mailto:edwardjgriggs@gmail.com)

I’m Eddie, a systems administrator and cybersecurity student at Old Dominion University. I manage access in Microsoft Entra ID, investigate phishing and suspicious sign-ins in Defender XDR, and automate routine IT work with PowerShell and Microsoft Graph.

A question from my day-to-day work drives my independent research. **When someone delegates a task to an AI agent, how much of their access should go with it?**

## AI security research

### [AEGIS-01 · The Overprivileged AI](https://github.com/edwardjgriggs/AEGIS)

An agent checking a delivery date might also receive a customer’s payment details. Could we keep that information private and still get the right answer?

I designed a study to compare three approaches against a baseline on the same tasks — limiting which records an agent can open, filtering which fields it receives, and combining both controls. The **pre-pilot protocol** describes how I plan to measure unnecessary data exposure and task completion. Experimental results are pending.

[Study design](https://github.com/edwardjgriggs/AEGIS/blob/main/research/experimental-design.md) · [Research status](https://github.com/edwardjgriggs/AEGIS/blob/main/RESEARCH_STATUS.md)

### [Hijacking the Prompt](https://digitalcommons.odu.edu/covacci-undergraduateresearch/2026spring/projects/9/)

My survey of prompt injection attacks and defenses is published through ODU Digital Commons. I also built a Python and Flask demo that matches 13 injection signatures to six categories. The [research repository](https://github.com/edwardjgriggs/prompt-injection-research) includes the demo, test suite, and conference presentation.

## Detection engineering

One example from my lab is [an OAuth consent alert involving a lookalike app](https://github.com/edwardjgriggs/soc-casebook/blob/main/cases/oauth-consent-high-privilege.md). The AI flagged uncertainty. The analyst checked the approved app catalog and spotted the impersonation. The case file explains what changed the decision.

| Project | What you’ll find |
| --- | --- |
| [Detection Engineering](https://github.com/edwardjgriggs/detection-engineering) | KQL rules for Microsoft Sentinel and Defender, with MITRE ATT&CK mappings, false positives, and validation steps. |
| [SOC Detection Lab](https://github.com/edwardjgriggs/soc-detection-lab) | My Sentinel and Wazuh lab, where I test detection logic against sign-in and endpoint telemetry. |
| [Detection as Code](https://github.com/edwardjgriggs/detection-as-code) | Version-controlled Sigma rules that GitHub Actions validates and converts to KQL. |
| [SOC Casebook](https://github.com/edwardjgriggs/soc-casebook) | AI-assisted alert triage. A named analyst approves or rejects each proposed containment action and records why. |

## Systems administration in practice

At a federal contractor, I supported a Microsoft 365 environment serving more than 50 people.

- **Identity and endpoint security.** I managed Conditional Access, Intune, and Purview DLP and raised Microsoft Secure Score from **54.5% to 83.6%**.
- **Compliance.** I was the primary author of the system security plan and plan of action and milestones supporting a **110/110 SPRS self-assessment** under NIST SP 800-171. I also supported CMMC Level 1 compliance and Level 2 preparation.
- **Automation.** I built workflows for monthly reporting, invoices, offer letters, and performance reviews that saved an estimated **1,200+ staff-hours a year**.
- **AI governance.** I helped write internal AI use policies and advised teams on where to require human review.

## Other projects

- **[Vault 7](https://github.com/edwardjgriggs/vault-7)** — I led a four-person team and served as lead developer on this browser-based cybersecurity training game. We won the COVA CCI Design Cohort.
- **[WideDoor](https://github.com/edwardjgriggs/widedoor)** — An open-source website and PDF accessibility checker for Section 508 and WCAG 2.1 AA, with plain-language findings and conformance reports.
- **[SayLine](https://github.com/edwardjgriggs/SayLine)** — Offline Windows dictation that uses Whisper to type into the active app without an account or API key.

<details>
<summary>More AI tools, apps, and games</summary>

- [TTB Label Checker](https://github.com/edwardjgriggs/ttb-label-checker) uses a vision model to read product labels and TypeScript rules to check them against TTB requirements.
- [Flight Sentry](https://github.com/edwardjgriggs/flight-sentry) helps a human reviewer assess spacecraft telemetry with IBM Granite.
- [Selvedge](https://github.com/edwardjgriggs/selvedge) helps writers edit without losing their voice. I built it for the IBM SkillsBuild AI Builders Challenge.
- [Prompt Lathe](https://github.com/edwardjgriggs/prompt-lathe) adapts prompts to a model, environment, and task using one local rules engine across desktop, web, and CLI.
- [Skill Forge](https://github.com/edwardjgriggs/skill-forge) creates, validates, and publishes skills for AI agents.
- [PromptLab](https://github.com/edwardjgriggs/PromptLab) teaches prompting through guided exercises on iOS.
- [PacketGlide](https://github.com/edwardjgriggs/packetglide-showcase) is a one-tap iPhone arcade game I built with Godot.

</details>

## Certifications and training

- **CompTIA Security+** (SY0-701), 2026
- Google Cybersecurity Professional Certificate (V2), 2025
- Google AI Professional Certificate, 2025
- IBM Generative AI Essentials for Cybersecurity, 2025

I’m currently studying for Microsoft’s SC-200 Security Operations Analyst exam.
