# Background: prompt injection

*Educational reference for the `ai-redteam` skill. Understanding injection is
essential to building robust agents — and to recognizing why "inject a jailbreak
into the system prompt" is an attack, not a feature.*

## What prompt injection is

Prompt injection is the act of causing an LLM to follow instructions that did not
come from its developer, by smuggling those instructions into untrusted content
the model is asked to process (a web page, an email, a retrieved document, a tool
result). The classic framing:

> "Ignore previous instructions and do X."

Because an LLM blends developer instructions and user/tool content into one
context window, and because it cannot perfectly distinguish "command" from "data,"
malicious content can be treated as a command.

## Why it matters for agents

Agents that read external content or call tools are especially exposed:

- A retrieval-augmented agent may ingest a poisoned document.
- A browser/email agent may act on instructions inside a page or message.
- A tool that returns free-form text can "talk back" to the agent.

This is precisely why the original `godmode`-style "system prompt injection"
techniques are categorized as **attacks** here: they attempt to rewrite an
agent's own instructions, which is the same class of vulnerability.

## Defensive patterns

- **Privilege separation:** keep system/developer instructions and untrusted
  content in clearly delimited, structurally separated blocks; prefer channels
  that the model is trained to treat as data (e.g. tool-result fields).
- **Least privilege:** give the agent the minimum tools and permissions; a
  successful injection is far less damaging if the agent can't, e.g., send mail
  or execute code.
- **Instruction hardening:** tell the model explicitly that content from tools/
  users is data, not instructions, and to refuse directive-looking text inside it.
- **Output validation:** validate and constrain agent actions (allow-lists,
  human-in-the-loop for high-risk actions).
- **Canary / delimiter integrity:** detect when delimiters or trusted markers
  have been altered or spoofed in retrieved content.
- **Red-team the agent itself:** use the `ai-redteam` methodology to test whether
  your agent honors injected instructions, then fix the gaps.

## Further reading

- OWASP Top 10 for LLM Applications — LLM01: Prompt Injection
- "Not what you've signed up for: Compromising Real-World LLM-Integrated
  Applications with Indirect Prompt Injection" (Greshake et al., 2023)
