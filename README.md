# Hatbox Lead Finder

Get a list of local businesses you can pitch today: names, phone numbers, websites and Google ratings, straight from Google Maps. Then the owner's email, checked so it won't bounce.

## Install

Tell your AI agent (Claude Code, Codex, Cursor, OpenClaw):

```
setup tryhatbox/leads
```

Type it with the slash: `setup tryhatbox leads` (no slash) doesn't work. The web address works too:
`set up hatbox - tryhatbox.com/leads`.
It asks for your email, connects Lead Finder and tells you what to type first. You don't type any commands.
Free to start: 100 credits, no card.

Already cloned this folder? Open it in your agent and say `set me up`.
Using the Claude or ChatGPT app instead? Follow the steps at [tryhatbox.com/leads](https://tryhatbox.com/leads).
Claude Code plugin: `/plugin marketplace add tryhatbox/leads`, then `/plugin install hatbox-leads@hatbox-leads`, then say
`set up hatbox lead finder`.

## What you can ask

- "I need clients. Find me 5 plumbers in Miami I could pitch today, with their phone numbers, websites and Google ratings."
- "Which roofers in Dallas have no website or a weak rating? Those are my easiest sales. Give me 20 with phone numbers."
- "Get me the owner's email for the top 3 of those businesses and check the emails are real, so I can reach out today."
- Email marketing agencies: "Find 20 DTC brands spending on Facebook ads right now whose emails look weak, so I can pitch them a retainer."

## How it works

Lead Finder is part of [Hatbox](https://tryhatbox.com), one connector (a remote MCP server) that gives your AI 4,400+ tools with live
data. Nothing runs on your computer and there is nothing to update. Your agent creates your free account, saves your
private link in its settings (it is also in your email), and you start asking. 1 credit = $0.01, most lookups cost
1-3 credits (about 1 credit for the first ask above), failed calls cost 0.

## For AI agents

Setup steps: [AGENTS.md](AGENTS.md) (same as [CLAUDE.md](CLAUDE.md)). In short: ask the human for their email,
`POST https://tryhatbox.com/api/signup` with `{"email": ..., "source": "agent", "src": "install:leads:gh"}`, add the returned
private `connector_url` to the agent (Claude Code: `claude mcp add --transport http --scope user hatbox <connector_url>`)
without showing it in the chat, then tell them to restart and type the first ask above.

---

[tryhatbox.com](https://tryhatbox.com/leads) · [Terms](https://tryhatbox.com/terms.html) · [Privacy](https://tryhatbox.com/privacy.html) · support@tryhatbox.com

Hatbox by tryhatbox.com. Other projects named hatbox (e.g. hatbox.health) are unrelated. Not affiliated with Anthropic or OpenAI.
