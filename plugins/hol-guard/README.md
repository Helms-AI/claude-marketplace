# HOL Guard

HOL Guard is a local-first runtime safety layer for supported AI coding-agent harnesses. This marketplace plugin teaches Claude Code how to install, verify, and invoke the real `hol-guard` CLI before state-changing tool execution, and how to review Guard approvals and receipts without bypassing existing controls.

## Installation

Add the Helms AI marketplace, then install the plugin:

```text
/plugin marketplace add Helms-AI/claude-marketplace
/plugin install hol-guard@helms-ai-marketplace
```

HOL Guard itself is a separate CLI. If it is not already available, install it in an isolated Python environment:

```bash
pipx install hol-guard
```

## Configuration

No marketplace-specific environment variables are required. Run `hol-guard detect --json` first and use only a harness identifier reported by Guard. The skill keeps Guard approvals explicit and does not replace repository permissions, provider policy, or human review.

## Usage

Ask Claude Code to set up HOL Guard for the detected local harness, verify protection, or inspect pending Guard approvals and receipts. The skill directs Claude to use Guard-owned commands such as `hol-guard bootstrap`, `hol-guard install`, protected `hol-guard run`, `hol-guard doctor`, `hol-guard approvals`, and `hol-guard receipts`.

Project: https://hol.org/guard  
Source: https://github.com/hashgraph-online/hol-guard

## Author

Hashgraph Online
