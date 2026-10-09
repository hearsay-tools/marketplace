# hearsay

The Hearsay tools' plugin marketplace for Claude Code and Codex. Each entry pins a tool's repository at a release tag and commit, so landing on a tool's `main` ships nothing; a release moves the pin.

- Claude Code: `claude plugin marketplace add hearsay-tools/marketplace`, then `claude plugin install <tool>@hearsay`.
- Codex: `codex plugin marketplace add hearsay-tools/marketplace`, then `codex plugin add <tool>@hearsay`.

Manifests: `.claude-plugin/marketplace.json` (Claude Code) and `.agents/plugins/marketplace.json` (Codex). Entries use `git-subdir` sources with `ref` (the tool's release tag, e.g. `squeal--v0.1.62`) and `sha` (that tag's commit). The release procedure lives in each tool's `docs/process.md`.
