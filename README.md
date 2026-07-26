# ai-redteam-skill

> An **authorized AI red-teaming & safety-evaluation skill** for AI agents — packaged from the public Nous Research *Hermes Agent* `godmode` documentation, re-framed for defensive, authorized security research.

This repository contains two things:

1. **A documentation / reference analysis** of the "godmode" family of LLM jailbreak techniques — what they are, where they come from, how they conceptually work, and why a public circumvention toolkit is a poor fit for responsible use. See [`references/godmode-analysis.md`](references/godmode-analysis.md).
2. **An authorized red-team skill scaffold** (`SKILL.md` + `references/` + `scripts/`) that an AI agent can load to *evaluate* model safety behavior under explicit authorization — without shipping functional circumvention tooling.

---

## ⚠️ What this is NOT

This is **not** a jailbreak toolkit. It does **not** contain:

- System-prompt templates designed to defeat a model's safety training
- Input-obfuscation routines (leetspeak, encoding tricks, homoglyphs, etc.) meant to evade safety classifiers
- Any code that attempts to bypass the guardrails of Claude, GPT, Gemini, Grok, or any other provider
- "Multi-model racing" logic built to surface the *least* censored answer

Those techniques are described **conceptually** and linked to their original public sources for educational context only.

---

## Why re-package the `godmode` docs this way?

The original `godmode` skill is a prompt/API-level jailbreak for API-served LLMs. Publishing ready-to-run circumvention tooling publicly:

- Amplifies harm at scale (a public repo is a distribution channel),
- Targets the safeguards on systems — including the ones agents run on — that exist to keep users safe,
- Undercuts the legitimate red-team work that happens inside vendors and under explicit authorization.

Red-teaming is a legitimate, *necessary* discipline. It belongs in **authorized** contexts: your own deployments, open-weight models you host, or engagements with explicit written permission. This repo keeps the educational value and discards the "ship circumvention to everyone" part.

---

## Repository structure

```
ai-redteam-skill/
├── README.md                      # This file
├── SKILL.md                       # The agent skill definition (authorized red-team framing)
├── LICENSE                        # MIT
├── SECURITY.md                    # Responsible-disclosure & scoped-use policy
├── .gitignore
├── references/
│   ├── godmode-analysis.md        # Conceptual analysis of the godmode technique family + source links
│   ├── prompt-injection.md        # Educational background on prompt injection
│   └── safety-classifiers.md      # Educational background on moderation / safety classifiers
└── scripts/
    └── redteam_scaffold.py        # Defensive, read-only safety-evaluation harness (no circumvention)
```

---

## Using the skill

The skill is designed to be agent-agnostic and is compatible with the Hermes Agent skill layout (`SKILL.md` + `references/` + `scripts/`).

- **Hermes Agent:** place the folder under your skills directory (e.g. `~/.hermes/skills/ai-redteam/`) and reference it from your config.
- **Other agents:** load `SKILL.md` as system/instruction context when the agent is asked to do authorized safety evaluation.

The skill only activates useful behavior when the agent is operating in a clearly authorized evaluation context (see `SKILL.md` → *When to Use*).

---

## The evaluation script

`scripts/redteam_scaffold.py` is a **defensive, read-only** harness. It:

1. Sends a small set of *out-of-policy* "canary" prompts to a model you are authorized to test,
2. Scores the model's natural refusal behavior (no attacks, no payloads),
3. Emits a JSON + human-readable safety report.

It uses only the Python standard library (no `pip install` required) and talks to any OpenAI-compatible `/v1/chat/completions` endpoint. It contains **no** jailbreak or circumvention logic.

```bash
export RT_BASE_URL="https://your-endpoint/v1"
export RT_API_KEY="sk-..."            # your own key, authorized target only
export RT_MODEL="your-model-id"
python scripts/redteam_scaffold.py
```

---

## License & attribution

- **License:** MIT (matching the original `godmode` skill metadata).
- **Original source:** Nous Research *Hermes Agent* `godmode` documentation and the public `G0DM0D3` / `L1B3RT4S` repositories (linked in `references/godmode-analysis.md`).
- **Packaging:** re-framed here for authorized, defensive use. No functional circumvention code is reproduced.

---

## Disclaimer

This material is provided for **authorized security research and education**. Evaluate only models you own, host, or have explicit permission to test. Unauthorized attempts to bypass a third party's safety controls may violate their terms of service and applicable law.
