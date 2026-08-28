---
name: hol-guard
description: Protect supported local AI coding-agent harnesses with HOL Guard before state-changing tool use. Use when setting up runtime protection, reviewing Guard approvals or receipts, or validating that a supported harness is protected.
---

# HOL Guard

Use HOL Guard as the runtime safety boundary for supported local coding-agent harnesses. Keep repository permissions, provider policy, and human approvals authoritative.

## Setup

1. Check `hol-guard --version`.
2. If HOL Guard is unavailable and the user asked to install it, prefer `pipx install hol-guard`.
3. Run `hol-guard detect --json` and use only an exact harness identifier reported by Guard. Do not invent aliases.
4. Run `hol-guard bootstrap`.
5. Replace `HARNESS_ID` in the following commands with that exact detected identifier, then run `hol-guard install HARNESS_ID`.
6. Verify protection with `hol-guard run HARNESS_ID --dry-run`, `hol-guard doctor HARNESS_ID --json`, and `hol-guard status`.
7. Launch protected work through `hol-guard run HARNESS_ID`.

For example, when detection reports `claude-code`, use `hol-guard install claude-code`, `hol-guard run claude-code --dry-run`, and then `hol-guard run claude-code`.

## Approvals and evidence

- Run `hol-guard approvals` to list pending requests.
- Run `hol-guard approvals open REQUEST_ID` only with an ID returned by `hol-guard approvals`.
- Run `hol-guard approvals approve REQUEST_ID` or `hol-guard approvals deny REQUEST_ID` only after the human has reviewed the request and risk reason.
- Use `hol-guard receipts`, `hol-guard inventory`, `hol-guard abom --format json`, and `hol-guard events` for audit evidence.

## Safety rules

- Never bypass Guard approvals.
- Never claim a harness is protected without successful Guard status or doctor evidence.
- Prefer Guard-owned configuration changes over hand-editing harness policy files.
- If setup or verification fails, stop state-changing work and report the blocker.
