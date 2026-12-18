# Hatbox Trend Finder

Know what's blowing up in your niche today, so your next post rides a proven idea instead of a guess.

## Install

Tell your AI agent (Claude Code, Codex, Cursor, OpenClaw):

```
setup tryhatbox/social
```

Type it with the slash: `setup tryhatbox social` (no slash) doesn't work. The web address works too:
`set up hatbox - tryhatbox.com/social`.
It asks for your email, connects Trend Finder and tells you what to type first. You don't type any commands.
Free to start: 100 credits, no card.

Already cloned this folder? Open it in your agent and say `set me up`.
Using the Claude or ChatGPT app instead? Follow the steps at [tryhatbox.com/social](https://tryhatbox.com/social).
Claude Code plugin: `/plugin marketplace add tryhatbox/social`, then `/plugin install hatbox-social@hatbox-social`, then say
`set up hatbox trend finder`.

## What you can ask

- "I want my next post to blow up. What's going viral on TikTok for 'meal prep' this week? Show views and the hook of each."
- "Find Instagram reels about 'skincare routine' that crushed the creator's average, and give me 10 hooks I can use."
- "Look up @garyvee on TikTok: followers, his 5 most-viewed recent videos, and what they have in common."

## How it works

Trend Finder is part of [Hatbox](https://tryhatbox.com), one connector (a remote MCP server) that gives your AI 4,400+ tools with live
data. Nothing runs on your computer and there is nothing to update. Your agent creates your free account, saves your
private link in its settings (it is also in your email), and you start asking. 1 credit = $0.01, most lookups cost
1-3 credits (about 1 credit for the first ask above), failed calls cost 0.

## For AI agents

Setup steps: [AGENTS.md](AGENTS.md) (same as [CLAUDE.md](CLAUDE.md)). In short: ask the human for their email,
`POST https://tryhatbox.com/api/signup` with `{"email": ..., "source": "agent", "src": "install:social:gh"}`, add the returned
private `connector_url` to the agent (Claude Code: `claude mcp add --transport http --scope user hatbox <connector_url>`)
without showing it in the chat, then tell them to restart and type the first ask above.

---

[tryhatbox.com](https://tryhatbox.com/social) · [Terms](https://tryhatbox.com/terms.html) · [Privacy](https://tryhatbox.com/privacy.html) · support@tryhatbox.com

Hatbox by tryhatbox.com. Other projects named hatbox (e.g. hatbox.health) are unrelated. Not affiliated with Anthropic or OpenAI.
