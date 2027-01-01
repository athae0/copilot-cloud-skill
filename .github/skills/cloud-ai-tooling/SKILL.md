---
name: cloud-ai-tooling
description: Efficient cloud-agent tool setup and token-aware implementation. Use for repository setup, focused investigation, builds, tests, and reducing context usage.
---

# Cloud AI Tooling

## Purpose

Prepare the Copilot cloud environment, use available tools deterministically, and minimize token consumption.

## Environment setup

The setup workflow may preinstall repository dependencies and standard command-line tools. Prefer:

- `rg` for code search
- `jq` for structured JSON
- `python3` and `node` for focused scripts
- `gh` for GitHub operations
- existing project scripts for build and test

Do not add broad or untrusted package installation to an agent task unless the repository manifest or existing CI requires it.

## Investigation

1. Search for the exact symbol, configuration, or behavior before reading surrounding files.
2. Read only the relevant lines and nearest tests.
3. Prefer a package-manager or repository script over manual setup.
4. Keep intermediate tool output bounded; do not echo large logs or generated artifacts.
5. Record established facts, decisions, and remaining acceptance criteria in concise working notes.

## Token efficiency

- Summarize large files before repeating any of their content.
- Use structured searches and focused diffs instead of full-file dumps.
- Avoid re-reading settled facts; continue from established findings.
- Remove superseded analysis rather than carrying it forward.
- Use a final response of only 1-3 paragraphs unless detail is necessary.

## Context limits

No setup workflow can create a millions-token context window. Context capacity is controlled by the selected model and GitHub Copilot platform. Large runners improve CPU, memory, disk, and network capacity, not prompt length.
