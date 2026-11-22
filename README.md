# ashr

A phone-in-the-loop approval supervisor for AI coding agents: a laptop hub rates each "can I run this?" request with a rule-based guard, lets low-risk ones through, and sends the rest to a phone web app where you allow or deny with a swipe.

**Status: experimental prototype** (version 0.1.0, started as a hackathon project). The guard is a set of string and regex heuristics, not a sandbox. Tested only by the author's own tests on macOS (Node 24). Read [docs/THREAT-MODEL.md](docs/THREAT-MODEL.md) for the known gaps before relying on it.

<p align="center">
  <img src="docs/demo.gif" width="300" alt="ashr demo: mobile triage for coding agents" />
</p>

<p align="center">
  <img src="docs/plan/ui-1-inbox.png" width="200" alt="Inbox" />
  <img src="docs/plan/ui-2-swipe.png" width="200" alt="Swipe right to allow" />
  <img src="docs/plan/ui-3-deny.png" width="200" alt="Deny with a reason" />
</p>

## Why it exists

Coding agents stop and wait when they need permission, and the usual alternative, auto-approve, lets them run anything. ashr tries a middle path: obviously safe commands pass without a ping, and only the ones that look risky wait for a person, wherever that person is.

## Quick start

Requires Node 24 or newer and git. No `npm install` is needed.

```bash
git clone https://github.com/Ethan-da-Tech-Wizard/ashr.git
cd ashr
npm test        # run the test suite
npm run hub     # start the hub and print a one-time pairing link
```

### Visual Walkthrough & Execution Previews

![Phone Approval Supervisor](docs/assets/ashr_phone_approval_flow.svg)

![Risk Evaluator Pattern Barrier](docs/assets/ashr_terminal_guard.svg)

Real output of `npm run hub` (2026-11-21, Node 24.22.1; the pairing token and LAN address are removed here):

```text
ashr hub on port 7792

Pair your phone (one time, 10 min): http://<lan-ip>:7792/?pair=<token>

(install qrencode for a terminal QR code)
```

---

## 🤖 Open-Source AI Agent Standards: Read Here First

Building autonomous agent workflows without accumulated technical debt or accidental leaks requires rigorous engineering discipline. Read our public standards:

👉 **[MAGI LOOK HERE: AI Coding Foundations & Engineering Standards](MAGI_LOOK_HERE.md)**  
👉 **[The Magi Bible: Architecture & Multi-Agent Collaboration](MAGI_BIBLE.md)**  

Key Disciplines Codified:
* **Rule 16 Hyper-Documentation:** Mandatory 4-line metadata headers, typed docstrings, and $\ge 25\%$ comment density.
* **Standard Library Invariants ($0.00 Spend):** No external cloud APIs or brittle supply chains for baseline security.
* **Adversarial Multi-Agent Friction:** Hard separation between implementing seats and reviewing seats.
* **Zero-PII Public Gates:** Automated pre-export sieves protecting private keys, internal IPs, hostnames, and paths.

---

Real output of the guard on three commands (`score()` from `guard/rules.mjs`):

```text
npm test                      => {"risk":"low","reasons":[],...}
git push --force origin main  => {"risk":"high","reasons":["force push","git push","unrecognized command"],...}
rm -rf ~/projects             => {"risk":"high","reasons":["recursive or forced delete","writes outside project","unrecognized command"],...}
```

## Usage

- `npm run pair` prints a fresh pairing code for another phone.
- `npm run fake` sends fake agent requests so you can try the phone UI.
- Phone UI only, with fake data: `python3 -m http.server 7780 -d app`, then open `/?demo=1`.
- `bash scripts/start-agents.sh auth nav` opens one git worktree per agent in tmux.
- `npm run hub:tunnel` starts the hub and opens a Cloudflare quick tunnel so a phone off your Wi-Fi can reach it. It needs `cloudflared` installed and exposes the login page on a public URL.
- Claude Code reaches the hub through HTTP hooks (`hooks/claude-settings.json`); a Gemini hook script is `hooks/gemini-hook.mjs`. The HTTP API is in [docs/CONTRACT.md](docs/CONTRACT.md).

## Configuration

All settings are environment variables; there is no config file.

| Variable | Meaning | Default |
|---|---|---|
| `PORT` | Hub port | 7777 |
| `ASHR_TOKEN` | Fixed admin token instead of a generated one | generated |
| `ASHR_PUBLIC_URL` | Public (tunnel) URL used in pairing links | LAN address |
| `ASHR_NO_START_CODE` | Skip the first pairing code at start | off |
| `ASHR_OWNER` | Name shown on the phone for this laptop's agents (must look like a GitHub login) | from `gh`, git config, or your user name |
| `ASHR_NTFY_TOPIC` | Send push alerts through the public ntfy.sh service | off |
| Gemini / Grok keys | In `~/.config/ashr/keys.env` or the environment; used for the optional "explain this" feature (command text is sent to that provider) | off |
| `ASHR_AWS_VAULT_BUCKET` + AWS credentials | Optional audit log uploaded to your own S3 bucket. Without them it only computes the hash chain and uploads nothing | off |
| `ASHR_SECRET_SHIELD` | Path to a separate [git-secret-shield](https://github.com/Ethan-da-Tech-Wizard/git-secret-shield) checkout for an extra secret scan | off |

Features that call outside services (ntfy, Gemini, Grok, S3, Cloudflare) need network access and your own accounts or keys, and send data to those services. With none of them configured the hub sends nothing to those services (it runs local `gh` and `git` commands to find the owner name).

## How it works

```text
app/     static phone web app (pair by one-time link, swipe to decide)
hub/     HTTP + Server-Sent Events server, in-memory state, pairing/auth, tmux bridge, optional notify/explain/S3 log
guard/   tokenizer + rules that rate a tool call low / medium / high
hooks/   Claude Code and Gemini hook configuration
scripts/ demo agents, pairing, tunnel, tmux worktree launcher
test/    node --test suites
```

An agent hook POSTs a request to `/hook/*` (loopback only). The guard rates it. Low risk is allowed at once; medium and high wait as an "ask" that the paired phone sees over SSE and answers through `/api/*` with a bearer token. State lives in memory; restarting the hub forgets it.

## Tests

```bash
npm test        # node --test test/*.test.mjs
```

Observed 2026-11-21 on macOS with Node 24.22.1, scratch `HOME` and `TMPDIR`, no installs: tests 219, pass 218, fail 0, skipped 1. The skipped test (`real git-secret-shield flags what the regexes miss`) needs a separate checkout of [git-secret-shield](https://github.com/Ethan-da-Tech-Wizard/git-secret-shield):

```bash
git clone https://github.com/Ethan-da-Tech-Wizard/git-secret-shield ../git-secret-shield
npm run test:shield
```

With that checkout the same run showed 219 of 219 passing. CI (`.github/workflows/ci.yml`) runs `npm test` on Ubuntu 24.04 and macOS with Node 24. These are the author's own tests, not an independent audit.

## Security notes and limits

- The guard judges strings. Obfuscated commands, scripts that run later and renamed binaries can be scored low and run without asking.
- Anyone holding the pairing token can approve commands and type into agent terminals. The token is in the pairing URL and does not expire while the hub runs.
- The hub listens on all interfaces; the LAN pairing URL is plain HTTP. A tunnel exposes the login page on a public URL.
- Approval history is kept in memory (last 50) and is lost on restart.
- Agent worktrees isolate files, not processes.
- The laptop must stay awake and online for approvals to work.
- Features that call outside services (ntfy, Gemini, Grok, S3, Cloudflare) need network access and your own accounts or keys.
- Planned but not done: one token per agent, read-only phone tier.
- Not a security boundary: run agents you do not trust in a real sandbox.
- Vulnerabilities: use GitHub's private vulnerability reporting (Security tab). See [SECURITY.md](SECURITY.md).

## AI assistance

Much of this code, its tests and its documentation was written with AI coding assistants under the author's direction and review.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Questions and bugs: [GitHub Issues](https://github.com/Ethan-da-Tech-Wizard/ashr/issues). `docs/PITCH.md` is the original hackathon script, kept for history.

## License

Dual-licensed under either of:

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE))
- MIT License ([LICENSE-MIT](LICENSE-MIT))

at your option.

Copyright Ethan-da-Tech-Wizard.
