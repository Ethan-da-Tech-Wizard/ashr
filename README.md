# ashr

A small phone-in-the-loop supervisor for coding agents. A hub on your laptop receives each "can I run this?" request from a coding agent, scores the command with a rule-based guard, lets low-risk ones through, and sends medium and high-risk ones to a phone web app where you allow or deny with a swipe.

**Status:** experimental prototype (version 0.1.0, started as a hackathon project). The guard is a set of string and regex heuristics, not a sandbox. Read [docs/THREAT-MODEL.md](docs/THREAT-MODEL.md) for the known gaps before relying on it.

<p align="center">
  <img src="docs/demo.gif" width="300" alt="ashr demo: mobile triage for coding agents" />
</p>

<p align="center">
  <img src="docs/plan/ui-1-inbox.png" width="200" alt="Inbox" />
  <img src="docs/plan/ui-2-swipe.png" width="200" alt="Swipe right to allow" />
  <img src="docs/plan/ui-3-deny.png" width="200" alt="Deny with a reason" />
</p>

## What it does

- The hub (`hub/`) runs on the laptop. Claude Code reaches it through its HTTP hooks (`hooks/claude-settings.json`); a Gemini hook script is also included.
- The guard (`guard/`) sorts each request into low, medium or high risk. Low risk (tests, reads, edits inside the working folder) is allowed with no ping. Medium (installs, pushes, network calls) and high (deletes, `.env`, key-like strings) go to the phone.
- The phone app (`app/`) is a static web page. Pair it by scanning the QR code the hub prints; each code works once.
- Optional extras: ntfy push alerts, an AI "what is this?" explanation using your own Gemini or Grok key, a hash-chained audit log that can be sent to an S3 bucket, and a tmux helper that opens one git worktree per agent.
- Node 24 built-ins only. There are no npm dependencies.

## Install and run

Requires Node 24 or newer and git.

```bash
git clone https://github.com/Ethan-da-Tech-Wizard/ashr.git
cd ashr
npm test        # run the test suite
npm run hub     # start the hub and print a pairing QR code
```

Other commands (see `package.json`):

- `npm run pair` prints a fresh pairing code for another phone.
- `npm run fake` sends fake agent requests so you can try the phone UI.
- `npm run hub:tunnel` starts the hub and opens a Cloudflare quick tunnel so a phone off your Wi-Fi can reach it. This needs `cloudflared` installed and sends traffic through a public URL.
- `bash scripts/start-agents.sh auth nav` opens agent worktrees in tmux.
- Phone UI only, with fake data: `python3 -m http.server 7780 -d app`, then open `/?demo=1`.
- The HTTP API is described in [docs/CONTRACT.md](docs/CONTRACT.md).

Optional environment: `ASHR_NTFY_TOPIC` (push alerts through the public ntfy.sh service), Gemini/Grok keys in `~/.config/ashr/keys.env` or environment variables (explanations are sent to those providers), `ASHR_AWS_VAULT_BUCKET` with AWS credentials (audit log upload; without them it runs in dry-run mode).

## Tests

```bash
npm test
```

Observed on a fresh clone, 2026-11-21, Node 24.22.1: 219 tests, 218 pass, 0 fail, 1 skipped. The skipped test (`real git-secret-shield flags what the regexes miss`) compares the guard with a separate checkout of [git-secret-shield](https://github.com/Ethan-da-Tech-Wizard/git-secret-shield) and only runs when you point at one:

```bash
git clone https://github.com/Ethan-da-Tech-Wizard/git-secret-shield ../git-secret-shield
npm run test:shield
```

With that checkout in place the same run showed 219 of 219 passing. These are the author's own tests, not an independent audit.

## Limits

- The guard judges strings. Obfuscated commands, scripts that run later and renamed binaries can be scored low and run without asking.
- Anyone holding the pairing token can approve commands and type into agent terminals. The token is in the pairing URL and does not expire while the hub runs.
- The hub listens on all interfaces; the LAN pairing URL is plain HTTP. A tunnel exposes the login page on a public URL.
- Approval history is kept in memory (last 50) and is lost on restart.
- Agent worktrees isolate files, not processes.
- The laptop must stay awake and online for approvals to work.
- Features that call outside services (ntfy, Gemini, Grok, S3, Cloudflare) need network access and your own accounts or keys.
- Planned but not done: one token per agent, read-only phone tier.

## AI assistance

Much of this code, its tests and its documentation was written with AI coding assistants under the author's direction and review.

## License

Dual-licensed under either of:

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE))
- MIT License ([LICENSE-MIT](LICENSE-MIT))

at your option.
