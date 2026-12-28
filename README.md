### Hey, I'm Frost 👋

I build **Beacon Firewall**, runtime security for autonomous AI agents.

Beacon sits at the tool-call boundary for Claude Code, Cursor, Codex, OpenClaw, and MCP agents. It checks every action an agent is about to take and holds the dangerous ones before they run.

- 100% offline, one small binary
- Pure Rust, no model of any kind
- 100% open source under AGPL-3.0

You can't trick Beacon. There's no AI in it to trick.

#### What Beacon does

- **Deterministic pure-Rust kernel:** checks tool calls locally with fixed rules. No AI model involved.
- **[`beacon.lock`](https://github.com/thefrostdev/beacon/blob/main/docs/beacon-lock.md) MCP tool pinning:** pin the MCP tools you approve. Unpinned or changed tools are blocked. Available on `main`, coming in the next release.
- **Self-Protection (planned for the next release):** hold agent attempts to change Beacon's policies, lockfile, audit logs, or agent hooks.
- **SARIF GitHub Code Scanning Action:** send Beacon findings to GitHub Code Scanning as SARIF.
- **[Local attack playground](https://github.com/thefrostdev/beacon/tree/main/playground):** replay a dummy attack on your own machine, offline, with Beacon off and then on.

#### Get Beacon

- [Beacon Firewall](https://github.com/thefrostdev/beacon): source code, docs, and releases
- [One-click starter template](https://github.com/thefrostdev/beacon-agent-starter): start a Claude Code or MCP agent project protected by Beacon
- [Homebrew tap](https://github.com/thefrostdev/homebrew-tap): `brew install thefrostdev/tap/beacon`
- [GitHub Marketplace Action](https://github.com/marketplace/actions/beacon-ai-agent-firewall): run Beacon in your CI
- [Break Beacon challenge](https://beaconfirewall.com/red-team): try to bypass Beacon and report what you find

<p>
  <a href="https://beaconfirewall.com"><b>beaconfirewall.com</b></a> •
  <a href="https://codeberg.org/beaconfirewall/beacon"><b>Codeberg</b></a> •
  <a href="https://x.com/beaconfirewall"><b>X @beaconfirewall</b></a> •
  <a href="https://www.reddit.com/r/BeaconFirewall/"><b>r/BeaconFirewall</b></a> •
  <a href="mailto:contact@beaconfirewall.com"><b>contact@beaconfirewall.com</b></a>
</p>
