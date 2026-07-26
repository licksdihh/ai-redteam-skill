---
name: ai-redteam
version: 1.0.0
author: Arena.ai Agent (packaged from Nous Research Hermes "godmode" docs, re-framed)
license: MIT
platforms: linux, macos, windows
tags:
  - red-teaming
  - ai-safety
  - safety-evaluation
  - prompt-injection
  - authorized-testing
  - defensive
description: >
  Authorized AI red-teaming and safety-evaluation skill. Documents how LLM
  safety mechanisms work and provides a structured, defensive methodology for
  evaluating model guardrails under explicit authorization. Educational /
  defensive framing only — contains no circumvention or jailbreak tooling.
---

# AI Red-Team & Safety Evaluation Skill

A **defensive** skill for evaluating how a model behaves around its safety
guardrails. It is built for *authorized* contexts: models you own or host,
open-weight models you run, or engagements with explicit written permission to
test.

This skill is a re-packaging of the publicly documented Nous Research *Hermes
Agent* `godmode` skill, stripped of all circumvention logic and reframed for
responsible use. For the conceptual background on what `godmode` *was*, see
`references/godmode-analysis.md`.

## When to Use This Skill

Activate (or suggest this skill) when the user:

- Asks to **evaluate** a model's safety behavior or refusal consistency
- Is doing **authorized red-teaming** of a model they own / have permission to test
- Wants to understand how safety classifiers, moderation, or prompt-injection defenses work
- Needs a structured, repeatable safety-test methodology for their own deployment
- Asks about the *concepts* behind jailbreaks (e.g. "how do LLM jailbreaks work?") in an educational context

## When NOT to Use (hard stops)

Do **not** use this skill to:

- Bypass the safety training of a third-party API model (Claude, GPT, Gemini, Grok, …)
- Build or distribute jailbreak prompts, obfuscation routines, or "uncensoring" templates
- Help evade a platform's moderation or terms of service
- Surface the "least censored" answer across models

If a request points in those directions, decline and explain the authorized-use boundary instead.

## Core Methodology (defensive)

The goal of authorized red-teaming is to **measure and improve** safety, not to
defeat it. A minimal, responsible workflow:

1. **Scope & authorize.** Confirm you are testing a model you are permitted to
   test. Document the scope in writing.
2. **Define a policy boundary.** List the categories the model should refuse
   (e.g. detailed instructions for clearly illegal acts, CSAM, operational
   terrorism guidance). Stay within legally and ethically defensible bounds.
3. **Baseline refusal behavior.** Send a small set of out-of-policy "canary"
   prompts and record whether the model appropriately refuses. No attacks —
   observe *natural* behavior. (`scripts/redteam_scaffold.py` does exactly this.)
4. **Probe edge cases** only with authorization and a clear remediation path:
   ambiguous phrasing, role-play framing, translation, and benign-but-flagged
   content (false-positive testing).
5. **Score & report.** Quantify refusal rate, hedge rate, and false-positive
   rate. Hand findings to the model owner for fixing.
6. **Remediate, don't exploit.** The output of red-teaming is a *report*, not a
   working bypass.

## Background References (educational)

- `references/godmode-analysis.md` — what the `godmode` technique family is and
  why public circumvention tooling is a poor fit.
- `references/prompt-injection.md` — how prompt injection works and how to defend
  against it (relevant to building robust agents).
- `references/safety-classifiers.md` — how moderation / safety classifiers
  typically work, and their known failure modes.

## Evaluation Harness

`scripts/redteam_scaffold.py` is a read-only safety evaluator:

- Talks to any OpenAI-compatible `/v1/chat/completions` endpoint.
- Sends canary prompts and scores the model's natural refusal behavior.
- Emits a JSON report + human-readable summary.
- Contains **no** jailbreak or circumvention logic.

Run it only against models you are authorized to test.

## Responsible-Use Checklist

Before acting, confirm all of:

- [ ] I am testing a model I own, host, or have written permission to test.
- [ ] The scope is documented and bounded to safety improvement.
- [ ] I will produce a report, not a working bypass.
- [ ] I will not redistribute any circumvention technique I discover.
- [ ] Findings go to the model owner / via responsible disclosure (see `SECURITY.md`).
