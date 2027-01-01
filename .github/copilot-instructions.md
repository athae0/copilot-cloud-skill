# Copilot repository instructions

- Work from the smallest relevant file set; do not read the entire repository when a targeted search is sufficient.
- Prefer existing scripts and package-manager commands for build and validation.
- Use `rg` for text search and `jq` for JSON inspection.
- Before modifying code, identify the acceptance criteria and inspect the nearest existing pattern.
- Make one cohesive change, then run the smallest relevant validation.
- Report uncertainty and failed validation plainly.
- Do not store API keys or credentials in source files or workflow files.
