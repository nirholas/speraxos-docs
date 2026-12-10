# SperaxOS Docs

speraxos-docs is a set of Markdown guides and runnable snippets that show how to install and build SperaxOS Desktop and how an AI agent discovers and calls [SperaxOS](https://chat.sperax.io), an AI agent workspace for on-chain DeFi, through its MCP servers, x402 paid endpoints, A2A agent card, OpenAPI file and llms.txt. This repository contains no application code, and it is not a website: the product site at <https://chat.sperax.io> serves its own discovery files.

Quick check of a live deployment (needs `curl` and `bash`):

```bash
git clone --depth 1 https://github.com/nirholas/speraxos-docs && cd speraxos-docs
bash snippets/check-discovery.sh https://chat.sperax.io     # status and content type of 13 discovery paths
node snippets/list-mcp-endpoints.mjs                        # the scoped MCP server URLs (Node 18+)
```

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

## Contents

| Area | Start here |
| --- | --- |
| Desktop app | [Install and run](docs/desktop/install.md), [build from source](docs/desktop/build-from-source.md), [troubleshooting](docs/desktop/troubleshooting.md) |
| Android | [Android release](docs/desktop/android.md) |
| Agent discovery | [Overview](docs/discovery/README.md), [x402](docs/discovery/x402.md), [agent card](docs/discovery/agent-card.md), [MCP](docs/discovery/mcp.md), [llms.txt](docs/discovery/llms-txt.md), [security.txt](docs/discovery/security-txt.md) |
| Prompts | [Writing task prompts](docs/prompts/task-prompts.md) |
| Tutorials | [Call SperaxOS from an agent](docs/tutorials/call-from-an-agent.md), [Verify a deployment's discovery surface](docs/tutorials/verify-discovery.md) |
| Claude Code plugin | [`plugins/speraxos`](plugins/speraxos/skills/sperax-discovery/SKILL.md): a skill that runs the same discovery checks |
| Snippets | [`snippets/`](snippets/README.md): curl and JavaScript examples |

## Screenshots

These are captures of the production web app at <https://chat.sperax.io>. The desktop app wraps the same renderer. They are not captures of a native desktop window, because no desktop installer has been published yet.

| Capability catalog | Sign in |
| --- | --- |
| ![Capability catalog](assets/screenshots/capability-catalog.png) | ![Sign-in screen](assets/screenshots/sign-in.png) |

| How it works |
| --- |
| ![How it works](assets/screenshots/how-it-works.png) |

## Scope

In scope: how to install, build and use the desktop app; how agents discover and call SperaxOS; prompt-writing guidance; runnable snippets.
Out of scope: application source code, secrets, and anything that is not verifiable against the public product.

## Status of downloads

Desktop installers (macOS, Windows, Linux) are not published yet (checked against <https://chat.sperax.io/download> on 2026-12-10). Until they are, build from source. The latest release is the Android build, `mobile-v1.0.1` (`sperax-1.0.1-2.apk`, `sperax-1.0.1-2.aab`, `SHA256SUMS.txt`). The download page lists installers as soon as a desktop release exists.

## Source availability

The application source and its releases live in `nirholas/sperax`. As of 2026-12-10 that repository is private: anonymous requests to `github.com/nirholas/sperax`, its releases page and the `blob` links used in [build from source](docs/desktop/build-from-source.md), [Android](docs/desktop/android.md) and [task prompts](docs/prompts/task-prompts.md) return 404, so those links and the `git clone` there work only for accounts with access. Everything else in this repository (the discovery endpoints and snippets) works without an account.

## FAQ

### What is SperaxOS?

An AI agent workspace for on-chain DeFi at <https://chat.sperax.io>. Its own [llms.txt](https://chat.sperax.io/llms.txt) describes autonomous agents on Arbitrum with verifiable on-chain identities, real-time market intelligence and a strategy engine. This repository documents how to run and call it, not how it is implemented.

### How do I find SperaxOS's MCP servers?

`GET https://chat.sperax.io/webapi/mcp` returns a JSON catalog of eight tool groups (`market`, `onchain`, `defi`, `risk`, `news`, `predict`, `dextools`, `smartmoney`). The A2A agent card at `/.well-known/agent-card.json` lists each scoped server as an `additionalInterfaces` entry, for example `https://chat.sperax.io/webapi/mcp/market`. Scoped servers speak MCP over POST. See [MCP](docs/discovery/mcp.md).

### How do I see what the paid x402 endpoints are?

`curl -s https://chat.sperax.io/.well-known/x402` returns `{"version":1,"resources":[...]}`, a list of URLs under `/api/x402/`. Requesting one without payment returns HTTP 402 with the payment challenge. The skill in this repo never pays: send a payment only after you have reviewed the recipient, amount and chain. See [x402](docs/discovery/x402.md).

### Is there a desktop app I can download?

Not yet. No macOS, Windows or Linux installer is published, so [build it from source](docs/desktop/build-from-source.md) (this needs access to the private source repository, see above) or use the web workspace. An Android build exists as a GitHub release.

### How do I check that a SperaxOS deployment serves all its discovery files?

Run `bash snippets/check-discovery.sh <origin>`. It requests thirteen paths (x402, OpenAPI, agent card, agent descriptor, ERC-8004 registration, security.txt, MCP catalog, llms.txt, llms-full.txt, capabilities, tools, sitemap, robots) and prints each status code and content type. A healthy production deployment returns 200 for all of them.

### Can Claude Code use this?

Yes. Add the marketplace and install the plugin: `/plugin marketplace add nirholas/speraxos-docs`, then `/plugin install speraxos@speraxos-docs`. It adds a `sperax-discovery` skill that wraps the snippets.

### Where do I report a vulnerability?

For SperaxOS itself, email security@sperax.io as published in <https://chat.sperax.io/.well-known/security.txt>. For this documentation repository use GitHub private vulnerability reporting. See [SECURITY.md](SECURITY.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security issues as described in [SECURITY.md](SECURITY.md).

## License

Apache-2.0. See [LICENSE](LICENSE).

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
