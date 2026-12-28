### Hi there

I'm Frost, building **[Beacon Firewall](https://github.com/thefrostdev/beacon)** ([beaconfirewall.com](https://beaconfirewall.com)): an offline, deterministic runtime firewall in pure Rust for autonomous AI agents and MCP servers.

What happens if your AI agent gets hacked while you're asleep? Beacon puts a local enforcement layer between your agent and the shell, filesystem, network, and MCP tools so the agent is never the final authority on whether its own actions are safe.

### Live in Beacon v0.20.0
- **`beacon.lock` MCP Pinning:** lock MCP server tool manifests and hashes so rug-pulled or mutated tool descriptions fail closed before execution.
- **Self-Protection (`SELF_PROTECT_*`):** anti-tampering rules that block agents from modifying, disabling, or bypassing their own Beacon config, lockfiles, or hooks.
- **Phone Companion & Privacy:** leave an agent running overnight, get a phone alert on `HOLD`, and tap Stop or Allow Once ([privacy architecture](https://github.com/thefrostdev/beacon/blob/main/docs/phone-companion-privacy.md)).
- **One-Click Installers:** native macOS, Linux, and Windows `.exe` installer, plus Homebrew (`brew install thefrostdev/tap/beacon`) and multi-arch Docker (`ghcr.io/thefrostdev/beacon:v0.20.0`).

### Beacon Ecosystem
- [thefrostdev/beacon](https://github.com/thefrostdev/beacon) - core Rust firewall engine, hooks for Claude Code, Cursor, Codex, OpenClaw, and MCP proxy (`AGPL-3.0`)
- [thefrostdev/beacon-agent-starter](https://github.com/thefrostdev/beacon-agent-starter) - public GitHub template repo with Beacon pre-wired in CI + SARIF code scanning
- [thefrostdev/homebrew-tap](https://github.com/thefrostdev/homebrew-tap) - official Homebrew formula (`brew install thefrostdev/tap/beacon`)
- [GitHub Marketplace Action](https://github.com/marketplace/actions/beacon-ai-agent-firewall) - drop-in CI security gate (`uses: thefrostdev/beacon@v0`)
- [Break Beacon Challenge](https://github.com/thefrostdev/beacon/blob/main/docs/break-beacon.md) - public red-team challenge, Hall of Fame, and credited MIT test cases
