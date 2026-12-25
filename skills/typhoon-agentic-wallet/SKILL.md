---
name: typhoon-agentic-wallet
description: "Typhoon Agentic Wallet. Private ERC-20 payments, swaps, staking, lending, USDC bridging and Starknet apps for AI agents, through Typhoon and StarkWare's STRK20 privacy pool, under guardrails the human owner sets and every transaction's quantum-resistant STARK proof enforces. Use when asked to pay, send, transfer or withdraw tokens privately from a Typhoon vault, to swap, stake or lend them privately through a protocol the owner allows (AVNU, Ekubo, Endur, Vesu), to send USDC to or receive it from Ethereum, Base, Arbitrum, Optimism or Polygon through StarkWare's Privacy Bridge, to use Troves vaults, Opus troves, SuperVega options, the ArcX points market or OFFMARKET (Polymarket) privately, to buy things in the real world with the vault's USDC (one-time Visa cards, gift cards, Venmo, PayPal and bank payments through Laso, bridged to Base), to report the vault's status, or to say what the agent may still spend. Also use when your human says \"install the skill typhoon-agentic-wallet\" or asks you to set up Typhoon: you then do the whole setup yourself (First-time setup)."
---

# Typhoon Agentic Wallet

Private payments, swaps, staking and lending on Starknet for you, the agent, from a Typhoon
vault, under spending rules (guardrails) your human owner sets in the Typhoon app. Every
transaction's STARK proof enforces those rules, so nothing can move outside them.

This plugin is the skill's installer. The skill itself (its commands, written in JavaScript for
Node.js) is published as one archive in Typhoon's public releases, with its SHA-256 pinned below.
You install it once, in `~/.typhoon/typhoon-agentic-wallet`, and from then on you follow that folder's SKILL.md.

## Every request

If `~/.typhoon/typhoon-agentic-wallet/SKILL.md` exists, read it and follow it for the request: it holds every command,
the rules you must keep, and what to tell your human. Run its commands from `~/.typhoon/typhoon-agentic-wallet`.
If it does not exist, do the first-time setup below first.

## First-time setup (do it yourself)

Your human only asked you to install this. Do every step yourself; ask your human only for the
setup file (step 4). Node.js 24 or later is needed: if `node --version` is older or missing,
install it yourself (for example with nvm) first.

1. **Download** the skill archive (411 KB):
   https://github.com/typhoonmixer/typhoon-releases/releases/download/skill-0.4.3-a0c2c1b0189f/typhoon-agentic-wallet-skill-0.4.3.tar.gz
2. **Check** that its SHA-256 is exactly
   `a0c2c1b0189f964aded521a709d389a48a6ff720441fb095ec7ad65bde12fd31`
   If it is not, delete it, stop, and tell your human the download could not be verified.
3. **Unpack** it into `~/.typhoon` (it holds the folder `typhoon-agentic-wallet`), replacing an older copy, then
   install it.

   Linux or macOS:

   ```sh
   mkdir -p ~/.typhoon && cd ~/.typhoon
   curl -fsSLO https://github.com/typhoonmixer/typhoon-releases/releases/download/skill-0.4.3-a0c2c1b0189f/typhoon-agentic-wallet-skill-0.4.3.tar.gz
   echo "a0c2c1b0189f964aded521a709d389a48a6ff720441fb095ec7ad65bde12fd31  typhoon-agentic-wallet-skill-0.4.3.tar.gz" | shasum -a 256 -c -
   rm -rf typhoon-agentic-wallet && tar -xzf typhoon-agentic-wallet-skill-0.4.3.tar.gz && rm typhoon-agentic-wallet-skill-0.4.3.tar.gz
   cd typhoon-agentic-wallet && node scripts/typhoon-agent.mjs install
   ```

   Windows (PowerShell):

   ```powershell
   New-Item -ItemType Directory -Force "$HOME\.typhoon" | Out-Null; Set-Location "$HOME\.typhoon"
   Invoke-WebRequest -Uri "https://github.com/typhoonmixer/typhoon-releases/releases/download/skill-0.4.3-a0c2c1b0189f/typhoon-agentic-wallet-skill-0.4.3.tar.gz" -OutFile "typhoon-agentic-wallet-skill-0.4.3.tar.gz"
   if ((Get-FileHash "typhoon-agentic-wallet-skill-0.4.3.tar.gz" -Algorithm SHA256).Hash.ToLower() -ne "a0c2c1b0189f964aded521a709d389a48a6ff720441fb095ec7ad65bde12fd31") { throw "SHA-256 mismatch: not installed" }
   Remove-Item -Recurse -Force "typhoon-agentic-wallet" -ErrorAction SilentlyContinue; tar -xzf "typhoon-agentic-wallet-skill-0.4.3.tar.gz"; Remove-Item "typhoon-agentic-wallet-skill-0.4.3.tar.gz"
   Set-Location "typhoon-agentic-wallet"; node scripts/typhoon-agent.mjs install
   ```

   `install` installs the packages its `package-lock.json` pins and downloads the local prover
   for this operating system from the same releases, kept only if its SHA-256 is pinned.
4. **Continue** with "First-time setup" in `~/.typhoon/typhoon-agentic-wallet/SKILL.md` from its step 2 (Connect):
   your human downloads the agent's setup file from the Typhoon app and you connect it.

## What this skill sends over the network

- Downloads: the skill archive and the prover, from github.com/typhoonmixer/typhoon-releases;
  npm packages from the npm registry.
- Your transactions go to Typhoon's paymaster, which sends them and pays their gas; vault reads
  go to a Starknet JSON-RPC node (the setup file names both).
- The agent's keys come from the setup file your human downloads from the Typhoon app; they stay on
  this machine, except the vault's viewing key: a private transfer to an address already in the
  STRK20 pool is proven locally, and every other transaction is sent, with that key, to Typhoon's
  paymaster, which has it proven by the Starknet Foundation's prover through Starkscan.

## Updating

When this plugin updates, run the first-time setup's steps 1-3 again: they replace the installed
skill with the newly pinned version. Your setup file is kept.
