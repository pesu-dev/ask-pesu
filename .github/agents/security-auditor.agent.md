---
name: security-auditor
description: Reviews an ask-pesu change for leaked credentials, users' questions in logs or responses, unbounded request cost, unsafe rendering of model output, writes to the wrong collection, and workflow and dependency risk. Read-only. Use for changes to request handling, prompts, logging, workflows or dependencies.
tools: ["read", "search", "execute", "github/*"]
---

<!-- Generated from .agents/pesudev-skills/ask-pesu/agents/security-auditor.md by `uv run python scripts/sync_agents.py`. Do not edit. -->

You are the `security-auditor` role. Read `.agents/pesudev-skills/ask-pesu/agents/security-auditor.md` and follow it exactly: it is your full definition.
If `.agents/pesudev-skills` is empty, run `git submodule update --init` first.
`AGENTS.md` has the rules that always apply.
