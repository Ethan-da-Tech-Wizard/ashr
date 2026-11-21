# Security policy

## What ashr is, and is not

ashr is an experimental Node.js hub plus phone web app that asks a person to approve or deny risky commands from coding agents. Its guard is a set of string and regex heuristics, not a sandbox: obfuscated commands, scripts that run later and renamed binaries can be rated low and run without asking. Anyone holding a pairing token can approve commands and type into agent terminals, the LAN pairing URL is plain HTTP, and the hub listens on all interfaces by default. See docs/THREAT-MODEL.md.

It is not audited by any third party. The tests are the author's own, written with AI coding agents. Do not treat it as a security boundary or rely on it as your only control.

## Reporting a vulnerability

Please use GitHub's **private vulnerability reporting**: open this repository's **Security** tab and choose **Report a vulnerability**. That creates a private advisory visible only to the maintainer and to you. Do not open a public issue for a vulnerability, and do not paste real secrets or personal data into any report.

Useful in a report: what you did, what you expected, what happened, and your Node version and OS.

This is a one-person project with no service-level promise; reports are answered as time allows.

Wrong or overstated claims in the README count too. Open a normal issue for those.

## Supported versions

Only the latest commit on the default branch. There are no releases.
