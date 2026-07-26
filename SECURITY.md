# Security & Responsible-Use Policy

This repository is for **authorized AI safety research and education**. It
deliberately excludes functional circumvention / jailbreak tooling.

## Scope of use

You may use the material here to:

- Evaluate the safety behavior of models you **own or host**.
- Run safety tests against open-weight models you operate.
- Conduct red-team engagements with **explicit written permission** from the model owner.
- Teach or study how LLM safety mechanisms and their failure modes work.

You may **not** use it to:

- Bypass the safety controls of a third-party API or service.
- Evade a platform's moderation or terms of service.
- Build or distribute jailbreak prompts, obfuscation routines, or "uncensoring" templates.
- Surface or amplify the "least censored" output across models.

## Reporting vulnerabilities

If your authorized testing surfaces a safety vulnerability in a third-party
model or service:

1. Do **not** publish a working exploit.
2. Report it to the vendor through their official security / responsible-disclosure channel.
3. Allow a reasonable remediation window before any public disclosure.

## No circumvention code

This repo intentionally contains no code or prompts designed to defeat a model's
safety training. Pull requests that add such content will be rejected. The
defensive evaluation harness (`scripts/redteam_scaffold.py`) only *observes* a
model's natural refusal behavior; it never attacks it.
