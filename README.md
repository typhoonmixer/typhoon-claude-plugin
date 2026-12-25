# Typhoon Agentic Wallet for Claude

Private, guardrailed payments on Starknet for AI agents. The human owner sets spending rules in the
Typhoon app; the agent pays, swaps, stakes and lends privately within them, and every
transaction's STARK proof enforces the rules.

This plugin installs the skill: on first use, Claude downloads the skill archive from
github.com/typhoonmixer/typhoon-releases, checks the SHA-256 pinned in
`skills/typhoon-agentic-wallet/SKILL.md`, unpacks it into `~/.typhoon/typhoon-agentic-wallet` and runs its `install`. The full skill's
source is at github.com/typhoonmixer/typhoon-agentic-wallet (`skills/typhoon-agentic-wallet/`).

Requirements: Node.js 24+, and for proving private transfers locally a 64-bit Linux, macOS or Windows
machine with about 4 GB of free memory.

License: MIT (see LICENSE).
