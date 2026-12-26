# LLM Gateway Cost Tracker Skill for Grok

An LLM gateway cost tracker skill for Grok that budgets model calls across providers with guardrails.

This LLM gateway cost tracker is for creators and builders who use Grok and need a repeatable workflow instead of a one-off prompt. It solves this problem: You call several LLM providers and the monthly bill surprises you every time.

**Platform:** for Grok  
**Tier:** Advanced (Tinggi)

> Independent project for Grok. Not official and not endorsed by Grok.

## What it produces

A cost plan: per-task model routing, budget caps, usage log format, and alert thresholds.

## Install

To install this LLM gateway cost tracker: paste `SYSTEM-PROMPT.md` as a system / custom instruction for Grok, then give your request in the chat. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (providers and models used; task types and volume; monthly budget ceiling), then ask it to run the LLM gateway cost tracker workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Content office, 3 providers.

Output (shortened):

> Routing table, caps, weekly review format.

See `examples.md` for three worked examples.

## Guardrails

- Never log API keys or user secrets in usage records.
- Cost cuts must not remove safety or verification steps.

## FAQ

**Is this LLM gateway cost tracker official?** No. It is an independent, MIT-licensed skill for Grok, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Agent Eval and Observability Plan for Grok](https://github.com/Alkhasyyatulloh/grok-skill-agent-eval-observability-plan)
- [MCP Tool Safety Audit Skill for ChatGPT/Codex](https://github.com/Alkhasyyatulloh/codex-skill-mcp-tool-safety-audit)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
