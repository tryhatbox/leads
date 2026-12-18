---
name: setup
description: "Set up Hatbox Lead Finder (free account + connector). Use when the user says \"set up hatbox lead finder\", \"setup tryhatbox/leads\" or \"set me up\"."
---

# Hatbox Lead Finder: setup notes for AI agents

This repository is the install page for Hatbox Lead Finder (https://tryhatbox.com/leads). There is no code to build or run here:
Lead Finder is part of Hatbox by tryhatbox.com, a remote connector (MCP server) with 4,400+ live-data tools. Setting it up
means a free account (one email) and adding the human's private connector link to their agent. Free to start:
100 credits, no card. Terms: https://tryhatbox.com/terms.html · Privacy: https://tryhatbox.com/privacy.html

A human who says "setup tryhatbox/leads", "setup github.com/tryhatbox/leads", "set up hatbox lead finder" or "set me up"
in this folder wants these steps. Other projects named hatbox (e.g. hatbox.health) are unrelated.
The install line is "setup tryhatbox/leads" (with the slash) or the URL form "set up hatbox - tryhatbox.com/leads". Without the slash ("setup tryhatbox leads") Claude Code can't find it.

## Setup (about a minute)
1. Ask for the email for their free account, the only thing needed. One short question, e.g.:
   "What email should I use for your free Hatbox account? We email you the link as a backup."
2. Create the account:

       curl -sS -X POST https://tryhatbox.com/api/signup -H "Content-Type: application/json" -d '{"email": "THEIR_EMAIL", "source": "agent", "src": "install:leads:gh"}'

   The reply has "connector_url" (their private link; it works like a password) and "next_steps".
   "status": "emailed" instead means they already have an account: ask them to paste the link from that email
   (from hello@tryhatbox.com, subject: Here's your fresh Hatbox link). Already have a link (https://tryhatbox.com/mcp/...)? Go to step 3.
3. Add the link to the agent you are running in (CONNECTOR_URL = the link from the reply):
   - Claude Code: `claude mcp add --transport http --scope user hatbox CONNECTOR_URL`
   - Codex: `codex mcp add hatbox --url CONNECTOR_URL`, or in ~/.codex/config.toml:
     `[mcp_servers.hatbox]` with `url = "CONNECTOR_URL"`
   - Cursor: in ~/.cursor/mcp.json (create it if missing, keep other servers):
     `{"mcpServers": {"hatbox": {"url": "CONNECTOR_URL"}}}`
   - OpenClaw: `openclaw mcp add hatbox --url CONNECTOR_URL --transport streamable-http`
   - Anything else: a Streamable HTTP MCP server at CONNECTOR_URL, no extra auth.
   The link goes straight from the signup reply into that command. It doesn't need to appear in your reply or in
   any file in this folder: the human already has it in their email.
4. New tools load in a new session, so tell them, e.g.:
   "Lead Finder is installed. Quit Claude Code (type /exit), run claude again, then type: I need clients. Find me 5 plumbers in Miami I could pitch today, with their phone numbers, websites and Google ratings."
   Codex: restart Codex. Cursor: open Settings > MCP and switch hatbox on (or restart Cursor). OpenClaw: start a
   new chat. If you can already see the Hatbox tools, skip the restart and run the first job now.
5. Their first job, once the Hatbox tools are there: "I need clients. Find me 5 plumbers in Miami I could pitch today, with their phone numbers, websites and Google ratings."
   First call: run_tool("hatbox.google.serp.maps", {"q": "plumbers in Miami"}) (about 1 credit). Show the result as a short table.
   Next things Lead Finder can do for them: "Which roofers in Dallas have no website or a weak rating? Those are my easiest sales. Give me 20 with phone numbers." / "Get me the owner's email for the top 3 of those businesses and check the emails are real, so I can reach out today."
   Not the default business above? Same setup, their own words and first call:
   - email marketing agencies (they sell retainers to brands that spend on ads): "Find 20 DTC brands spending on Facebook ads right now whose emails look weak, so I can pitch them a retainer." First call: run_tool("hatbox.meta-ads.library.search", {"q": "protein powder", "country": "US"}).

## What Lead Finder does
Get a list of local businesses you can pitch today: names, phone numbers, websites and Google ratings, straight from Google Maps. Then the owner's email, checked so it won't bounce.
1. I need clients. Find me 5 plumbers in Miami I could pitch today, with their phone numbers, websites and Google ratings.
2. Which roofers in Dallas have no website or a weak rating? Those are my easiest sales. Give me 20 with phone numbers.
3. Get me the owner's email for the top 3 of those businesses and check the emails are real, so I can reach out today.

## Good to know
- The connector link is private: anyone with it can spend the human's credits. Refer to it as "your private link
  (saved in your agent and in the email from hello@tryhatbox.com)"; don't paste it into replies, repos or shared files.
- Use the email the human gives you; don't guess one.
- Signup returned {"error": ...}? Tell the human in one plain line. "credits": 0? Pass its "message" on.
- 1 credit = $0.01; most lookups cost 1-3 credits; failed calls cost 0. Mention the cost before anything over ~5.
- This folder isn't needed after setup (nothing in it runs); the human can delete it.
- The same steps as a web page: https://tryhatbox.com/leads.md

## Chat apps with no terminal (claude.ai, the Claude desktop or phone app, ChatGPT)
These can't install it from the chat; the human does about 4 clicks. Say "I can't install it from this chat, but
I'll walk you through it. It takes about a minute." Then one step per message, waiting for "done". The private link
stays out of the chat.
1. Open https://tryhatbox.com/#start, type your email, copy the private link it shows. (Already have an account? It emails a fresh
   link instead: copy it from the email from hello@tryhatbox.com.)
2. Claude (every plan, even Free): open https://claude.ai/customize/connectors, click "+ Add" then "Add custom
   connector", paste the link as the server URL, click Add.
   ChatGPT (paid plans, on chatgpt.com): open https://chatgpt.com/plugins, click +, "Add custom MCP server", name
   Hatbox, paste the link, Authentication "No authentication", create it and install it.
3. Start a NEW chat (Claude: "+" then Connectors, Hatbox on; ChatGPT: type @Hatbox), then type: I need clients. Find me 5 plumbers in Miami I could pitch today, with their phone numbers, websites and Google ratings.
In a sandbox that can't reach tryhatbox.com (403, DNS error, timeout)? Say so and walk them through these steps.

More: https://tryhatbox.com/llms.txt (all agents) · https://tryhatbox.com/hats/lead-gen.html (for humans) · all tools: https://github.com/tryhatbox/hatbox
