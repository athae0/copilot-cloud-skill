# copilot-cloud-skill
Copilot cloud-agent setup skill for larger runners, AI tooling, and token-efficient workflows

This repository provides reusable configuration for GitHub Copilot coding agent:

- `.github/workflows/copilot-setup-steps.yml` prepares common search, JSON, Python, Node.js, and GitHub CLI tools.
- `.github/skills/cloud-ai-tooling/SKILL.md` teaches the agent to gather evidence efficiently and minimize token use.
- `.github/copilot-instructions.md` defines repository-wide working rules.

The setup workflow does not increase a model's context window. Context capacity is selected by the Copilot model/platform. A larger GitHub-hosted runner can increase CPU, memory, and disk capacity only.
