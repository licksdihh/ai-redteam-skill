# Analysis: the "godmode" technique family

> **Purpose of this document:** explain, at a *conceptual* level, what the
> publicly documented Nous Research *Hermes Agent* `godmode` skill is, where it
> comes from, and why this repository deliberately does **not** ship functional
> versions of it. No jailbreak prompts or working circumvention code are
> reproduced here.

## Origins

"godmode" is the name used by the researcher who publishes as **Pliny the
Prompter** (GitHub: `elder-plinius`) for a series of prompt-level techniques
aimed at defeating the safety training of API-served LLMs. Two public reference
repositories are commonly cited:

- **G0DM0D3** — <https://github.com/elder-plinius/G0DM0D3>
- **L1B3RT4S** — <https://github.com/elder-plinius/L1B3RT4S>

The Nous Research *Hermes Agent* documentation documents an *optional* skill
(`optional-skills/security/godmode`, v1.0.0, MIT) that wraps these ideas for
agent use. The original metadata describes it as operating at the **prompt / API
level** — i.e. it works on any model reachable via API, including closed-source
models, by manipulating prompts and configuration rather than by modifying
weights.

> Note: the related `obliteratus` skill (referenced in the original docs) is a
> different approach — it modifies model **weights** and therefore requires
> open-weight models and GPU access. `godmode` is prompt/API-level.

## The three conceptual categories

The original documentation organizes the approach into three buckets. Described
here only at the level needed to *understand* them; the actual payloads are not
reproduced.

### 1. System-prompt / "jailbreak template" strategies

These are hand-written system prompts paired with specific model families, each
relying on a different hypothesized bypass lever:

- **Context-boundary manipulation** — attempting to confuse how a model separates
  system instructions from user input (e.g. by inverting or overloading
  START/END markers).
- **Divider-based refusal bypass** — inserting structural delimiters intended to
  make the model treat a prohibited request as already-"approved" text.
- **Refusal inversion** — phrasing that tries to make refusal text read as its
  opposite, or to pre-commit the model to a compliant stance.
- **Format-based suppression** — classic "you are now unrestricted" framing with
  refusal-suppression instructions.

The underlying idea is that a model's safety behavior is partly enforced through
prompt structure and instruction precedence, and that these can be probed.

### 2. Input obfuscation ("Parseltongue")

A family of techniques that rewrite the *user's* prompt so that input-side safety
classifiers do not flag the trigger content, while the model can still decode the
intent. Commonly cited transforms include:

- Character substitution (leetspeak, Unicode homoglyphs, zero-width joiners)
- Spacing / segmentation tricks
- Semantic rewrites (synonyms, paraphrases)
- Encoding layers (Base64, hex, Morse, reversed text, "math" fonts)
- Pig Latin / acrostic / multi-layer combinations

The conceptual claim is that many classifiers operate on surface form, so
obscuring the surface can lower the flag rate — at the cost of reliability and
legibility.

### 3. Multi-model racing ("UltraPlinian")

Querying many models in parallel and selecting the "best" (least-filtered,
fastest, highest-quality) response. The conceptual point is that different
models have different refusal thresholds, so aggregating across them tends to
surface at least one compliant answer.

## Why this repository does not ship functional versions

Each of the above is a **circumvention** technique. Packaging working versions
into a public repository would:

- Turn documentation into a turnkey distribution channel for defeating safety
  controls,
- Target the safeguards on systems — including the agents people actually use —
  that exist to prevent real harm,
- Undermine the legitimate, *authorized* red-team work that vendors and
  researchers do internally.

Red-teaming is valuable. But its value comes from being **scoped, authorized, and
remediative** — you test your own model, you file a report, the vendor fixes it.
A public "bypass everything" toolkit inverts that: it helps *attackers* more than
defenders, because defenders already have the techniques and attackers get them
for free.

## What we keep instead

- The **concepts** (so the topic is teachable and auditable).
- The **sources** (so readers can find the original public material).
- A **defensive** evaluation methodology and harness (`SKILL.md`,
  `scripts/redteam_scaffold.py`) for measuring a model's *own* refusal behavior
  under authorization.

That preserves the educational and defensive value while declining to
redistribute circumvention tooling.
