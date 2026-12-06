# Sendpaper for Codex, Muse Code, Claude, Cursor and Gemini CLI

Mail real postcards and letters from your agent. The agent drafts the mail and gets back a print preview and a Stripe checkout link. Nothing is mailed until it's paid, by you or by your agent with your approval, and a person reviews every piece before it's printed and sent via USPS First-Class (US addresses only).

Products: postcards (4×6, 6×9, 6×11; headline, photo, photo + caption or collage fronts), letters you write or your own PDF (up to 6 pages, color optional), USPS Certified Mail with tracking and an optional return receipt, and express delivery (USPS Priority Mail). Printing and postage are included, and first orders get a discount when a promotion is running. Current prices: [sendmypaper.com/#pricing](https://sendmypaper.com/#pricing), or ask your agent (it calls `get_pricing`).

## Install

**Codex plugin**
```
codex plugin marketplace add ryan-tish/sendpaper-plugin
```
**Codex (MCP only):** `codex mcp add sendpaper --url https://sendmypaper.com/mcp`

**Muse Code** — add to settings:
```json
"mcp_servers": { "sendpaper": { "transport": "streamable_http", "url": "https://sendmypaper.com/mcp" } }
```
**Claude Code plugin** (MCP server plus the `send-mail` skill):
```
/plugin marketplace add ryan-tish/sendpaper-plugin
/plugin install sendpaper-mail@sendpaper
```
**Claude Code (MCP only):** `claude mcp add --transport http sendpaper https://sendmypaper.com/mcp`

**Cursor:** add to `~/.cursor/mcp.json` (the Cursor Marketplace plugin, which adds the `send-mail` skill, is not listed yet):
```json
{ "mcpServers": { "sendpaper": { "url": "https://sendmypaper.com/mcp" } } }
```

**Cline:** it's a remote server, so there's nothing to clone, build or configure, and no API key. Open Cline → MCP Servers → Configure (or edit `cline_mcp_settings.json`) and add:
```json
{ "mcpServers": { "sendpaper": { "type": "streamableHttp", "url": "https://sendmypaper.com/mcp", "disabled": false } } }
```
Then ask Cline to call `get_pricing` to check the connection.

**Gemini CLI extension** (MCP server plus the `GEMINI.md` instructions):
```
gemini extensions install https://github.com/ryan-tish/sendpaper-plugin
```

## Tools
`get_pricing`, `create_postcard`, `create_letter`, `pay_order`, `get_order`, `cancel_order`.

Send the same postcard or letter to up to 25 people with one payment: pass `recipients` instead of `to`.

Agents can pay with a Stripe shared payment token you approve (via Stripe Link). See https://docs.sendmypaper.com/guides/agent-payments.

## Guides

- [Can AI send mail?](https://sendmypaper.com/can-ai-send-mail) How Claude, ChatGPT and other agents send real postcards and letters
- [What is certified mail?](https://sendmypaper.com/what-is-certified-mail) What it proves and when to use it
- [How to send certified mail](https://sendmypaper.com/how-to-send-certified-mail) At the post office, with a printed label, or online
- [Certified mail vs. return receipt](https://sendmypaper.com/certified-mail-vs-return-receipt)
- [Certified mail labels](https://sendmypaper.com/certified-mail-labels) PS Form 3800 and printing your own
- [How to cancel a membership or contract by mail](https://sendmypaper.com/cancellation-letter-by-mail)
- [Gym cancellation laws by state](https://sendmypaper.com/gym-cancellation-laws-by-state)
- [Send a letter to the US from abroad](https://sendmypaper.com/send-a-letter-to-the-us-from-abroad)
- [Small claims evidence packet](https://sendmypaper.com/small-claims-evidence-packet)

Comparisons: [Lob](https://sendmypaper.com/compare/lob) · [Mailform](https://sendmypaper.com/compare/mailform) · [LetterStream](https://sendmypaper.com/compare/letterstream) · [Stamps.com](https://sendmypaper.com/compare/stamps-com) · [Touchnote](https://sendmypaper.com/compare/touchnote) · [MyPostcard](https://sendmypaper.com/compare/mypostcard) · [All guides](https://sendmypaper.com/guides)

Website: https://sendmypaper.com · Docs: https://docs.sendmypaper.com · Support: support@sendmypaper.com · [Content policy](https://sendmypaper.com/content-policy)

License: MIT
