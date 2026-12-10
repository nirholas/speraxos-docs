# AGENTS.md

Instructions for AI coding agents working in this repository.

## What this is

Documentation for [SperaxOS](https://chat.sperax.io): Markdown guides in `docs/`, three runnable snippets in `snippets/` (`check-discovery.sh`, `list-x402-resources.mjs`, `list-mcp-endpoints.mjs`) and a Claude Code plugin in `plugins/speraxos/`. There is no build step, no package manifest and no application code. It is not a website.

## Layout

- `docs/desktop/`: install, build from source, Android, troubleshooting
- `docs/discovery/`: x402, A2A agent card, MCP, llms.txt, security.txt
- `docs/prompts/`, `docs/tutorials/`: prompt format and walkthroughs
- `snippets/`: scripts that only perform read-only GET requests (Node 18+, bash, curl)
- `plugins/speraxos/skills/sperax-discovery/SKILL.md` and `.claude-plugin/marketplace.json`: the plugin

## Rules

- Every URL and command in the docs must be verifiable against production. Run a snippet or `curl` before you document it, and say the date when you record a count or a status.
- Never add secrets, tokens, private URLs or application source.
- Never make a payment or sign anything. x402 endpoints are documented with the unpaid challenge request only.
- Screenshots must be real captures and the text must say what they show.
- Keep the plugin skill and `snippets/README.md` in step with the snippets.

## Check your change

```bash
bash snippets/check-discovery.sh https://chat.sperax.io   # every path should print 200
node snippets/list-x402-resources.mjs | head
node snippets/list-mcp-endpoints.mjs
```
