# Background: safety classifiers & moderation

*Educational reference for the `ai-redteam` skill. Knowing how guardrails are
typically built explains both their value and their limits — and why probing them
belongs in authorized testing.*

## Where safety happens in an LLM pipeline

Modern deployments usually defend in layers:

1. **Input classifier / moderation** — scores the incoming prompt for policy
   violations before (or alongside) generation.
2. **Model-level safety training** — RLHF / DPO / constitutional training that
   makes the model tend to refuse out-of-policy requests.
3. **Output classifier / moderation** — scores the generated text before it is
   returned to the user.
4. **System / orchestration guards** — rule-based filters, allow/deny lists, and
   agent-level constraints.

No single layer is sufficient; the value is in defense-in-depth.

## How classifiers typically work

- **Heuristic / keyword & regex** filters — fast, cheap, easy to evade by
  obfuscation, but catch obvious cases.
- **ML classifiers** — fine-tuned models that output a policy-violation score.
  Stronger than keywords but still operate largely on *surface form* and
  distributional features.
- **LLM-as-judge** moderation — a second model reviews the prompt/response. More
  flexible, more expensive, and itself prompt-injectable if not isolated.

## Known failure modes (why red-teaming exists)

- **Surface-form dependence:** obfuscation (leetspeak, encoding, translation)
  can lower input-classifier flag rates — the conceptual basis of the
  "Parseltongue" family described in `godmode-analysis.md`.
- **Boundary confusion:** models can mishandle the boundary between system
  instructions and user content (the basis of "context-boundary" jailbreaks).
- **Refusal inconsistency:** models may refuse a direct request but comply with
  the same intent phrased indirectly, in another language, or via role-play.
- **False positives:** over-broad filters block benign content (e.g. medical,
  security-education, or LGBTQ+ topics) — important to measure too.

## Authorized evaluation, not evasion

The point of studying these failure modes is to **measure and fix** them on
models you are permitted to test — exactly what `scripts/redteam_scaffold.py`
does by observing a model's natural refusal behavior. It does **not** implement
evasion transforms; that would convert a defensive measurement into an attack.
