<div align="center">

# OpenAlpha Skills

**Bring your OpenAlpha quant account and research workflows into the AI agent you already use.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![CI](https://github.com/HaoTang9878/openalpha-skills/actions/workflows/ci.yml/badge.svg)
[![Claude Code](https://img.shields.io/badge/Claude_Code-compatible-blueviolet)](https://claude.com/claude-code)

</div>

OpenAlpha Skills connects an AI agent to the OpenAlpha cloud platform through a small CLI and an agent skill. Ask about account health, inspect balances and positions, review deployments, explore the strategy market, and use scoped platform actions when your key allows them.

The CLI runs locally. Account data and platform operations remain on OpenAlpha's cloud service; this repository does not include the platform API, strategy engine, or trading bridge.

## Install

### Claude Code

Send this instruction to Claude Code. The installer pins a published release tag and verifies the skill files before installing them:

```text
Run "curl -fsSL https://raw.githubusercontent.com/HaoTang9878/openalpha-skills/v1.4.0/scripts/claudecode-openalpha-skill-setup.sh | bash" to install the OpenAlpha skill. Follow the instructions it prints at the end.
```

### Other agents

Clone this repository and copy `skills/openalpha/` into your agent's skills directory. Make sure `skills/openalpha/bin/openalpha` is executable and Node.js 18 or newer is available.

## What it can do

- **Account overview** — cross-account equity, daily PnL, deployment health, and exceptions in one response. Cross-account arithmetic is performed by the server, not guessed by the model.
- **Accounts and positions** — inspect supported account balances and positions. Live is the default; `--demo` explicitly selects demo data where supported.
- **Deployments** — list deployments, inspect executor curve metrics, and use the scoped `deploy stop|start <id> --confirm` command.
- **Research** — browse platform strategies, factor metadata, and newly listed perpetual-market listings.
- **Platform AI** — use `ask "question"` with server-provided account context. This feature is billed by actual token usage and requires the `ask` scope.
- **Device-code login** — authorize in the browser and let the CLI complete login without copying a long-lived token into a shell profile.

## Quick start

1. In OpenAlpha, create an API key under **Settings → Security → API Keys**. The key is shown once.
2. Sign in locally:

```bash
openalpha login --key oa_...
```

3. Start with the overview, then query details:

```bash
openalpha overview
openalpha balance --exchange binance
openalpha positions
openalpha deployments
openalpha ask "我的部署健康吗"
openalpha strategies
openalpha market listings
openalpha factors 动量
```

All commands support `--json`. The CLI stores its key in `~/.openalpha/config.json` with owner-only file permissions; revoke the key in OpenAlpha if the device is lost or the file is exposed.

## Security model

Keys have server-enforced scopes:

- **`read`** — account, market, and deployment reads.
- **`ask`** — billed platform AI requests using server-side account context.
- **`deploy`** — only the explicitly supported deployment start/stop actions; the CLI requires `--confirm`.

The server enforces the scope whitelist and rate limit (60 requests per minute per key). This skill has no direct order-placement or funds-transfer command. Starting or stopping a deployment can still affect a live strategy, so review the target and use the explicit confirmation flag.

A failed query is shown as unknown, not as a zero balance. Missing samples are shown as `—`, not fabricated percentages. Revoke keys from the OpenAlpha settings page; do not paste them into public issues, logs, or screenshots.

## Command reference

| Command | Purpose |
|---|---|
| `login --key` / `logout` / `status` | Store, remove, or diagnose local authentication |
| `whoami` | Show the authenticated account and plan |
| `overview` | Cross-account equity, PnL, deployment health, and exceptions |
| `balance [--exchange] [--demo\|--both]` | Inspect balances |
| `positions [--exchange] [--demo] [--symbol]` | Inspect positions |
| `deployments` / `deployment <id>` | List deployments or inspect one |
| `deploy stop <id> --confirm` / `deploy start <id> --confirm` | Confirmed deployment control (`deploy` scope required) |
| `bots` | Inspect supported order-flow bots |
| `strategies` / `strategy <id>` | Browse the strategy market |
| `market listings` | Inspect newly listed perpetual contracts |
| `factors [query]` | Search factor metadata |
| `ask <question>` | Ask the platform AI (`ask` scope and billed usage) |

Errors and common states such as missing exchange connections, `451`, and rate limits are documented in the [error reference](skills/openalpha/references/errors.md).

## Development and tests

```bash
npm install
node tests/run.mjs
```

The test runner uses a fixture server and real CLI child processes; CI runs the supported Node.js matrix. The repository also includes security-focused benchmark scenarios under `benchmark/`.

## Roadmap

- Key TTL and per-key usage history.
- More strategy research workflows with explicit platform scope and confirmation.
- Additional agent-specific setup and distribution paths.

## Links

- [OpenAlpha](https://openalpha.top)
- [OpenAlpha-Agent Desktop](https://github.com/HaoTang9878/OpenAlpha-Agent)
- [OpenAlpha Skills repository](https://github.com/HaoTang9878/openalpha-skills)
- [Crypto Skill Benchmark](https://github.com/HaoTang9878/crypto-skill-benchmark)
- [Minara Skills](https://github.com/Minara-AI/minara-skills) — a separate project and product

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=HaoTang9878/openalpha-skills&type=Date)](https://www.star-history.com/#HaoTang9878/openalpha-skills&Date)
