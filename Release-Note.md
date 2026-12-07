---
title: "agla-doc-tools Release Notes"
version: "0.3.1"
date: 2026-12-07
tags:
  - release
summary: >
  v0.3.1 updates dependencies for security, adds a Betterleaks runner and
  a jactionlint config, and normalizes file headers and license comments.
---

## Release Notes

## v0.3.1 (2026-12-07)

A security and maintenance release. No breaking changes.

### Highlights

- Security: dependencies updated; `glob`, `minimatch`, and `katex` overridden to newer majors
  - `pnpm audit` reports no known vulnerabilities
- New `runners/run-betterleaks.sh` for secret scanning
- Updated lint configs, Git hooks, and CI workflows (adds actions-lock)
- New jactionlint config `configs/jactionlint.yaml`
  - Rule severities are set (e.g. `missing-timeout` warn, `require-shell` error)
  - `max-run-lines` warns with max 120
  - `unpinned-uses` warns, with a ref-pin policy for `aglabo/ci-platform`
- File header and license comments normalized
  - Copyright and MIT license notices unified across configs, `bin/` scripts, and `.cmd` wrappers
  - `pnpm-workspace.yaml` gains a header; textlint, remark, and cspell headers are tidied

### Changes

- `bin/` scripts (including `bin/libs/run-node-bin`) now use `bash` shebangs instead of `sh`
- `.gitignore` adds project-specific allow rules for the `bin/` directory
- `.cmd` wrappers drop angle brackets around the copyright URL

### Dependencies and Requirements

- `packageManager` is now `pnpm@12.26.0`

## v0.3.0 (2026-10-19)

The first cleanup release as agla-doc-tools.
Lint runners now resolve config files automatically.
Tool wrappers now share a common runner.

### Highlights

- Lint runners resolve config files automatically
  - markdownlint / textlint / actionlint / ghalint read the global config first
  - The global config lives under `${XDG_CONFIG_HOME}` (or `~/.config`)
  - Without a global config, they fall back to a local config in `configs/`
  - They exit with an error if neither config is found
  - textlint now caches results in `.cache/textlint/`
- New lint runners for GitHub Actions workflows
  - `runners/run-actionlint.sh` and `runners/run-ghalint.sh` (read the global config, not a bundled config)
- Shared runner for `bin/` tool wrappers
  - cspell / markdownlint / remark / textlint run through `bin/libs/run-node-bin` (`.cmd` on Windows)
  - Shell wrappers are now executable

### Changes

- Improved dev environment setup (`scripts/setup-dev-env.sh`)
  - Checks lefthook and fetches aglabo tools
  - Runs all setup steps outside CI
- Updated the commit message hook (`prepare-commit-msg.sh`)
  - Accepts Git hook arguments
  - Restricts Claude to read-only tools
- dprint uses npm plugin references and now formats TOML files
- commitlint config migrated to ESM (`configs/commitlint.config.mjs`)
- git-cliff now groups ChangeLog entries by scope
- CI: reusable workflows (Betterleaks / actionlint / ghalint) updated to v0.4.0

### Removed (Breaking Changes)

- Runners: `run-shellcheck.sh` / `run-shellspec.sh` / `run-shfmt.sh`
- Configs: `.shellspec`, `configs/shellcheckrc`, `configs/actionlint.yaml`, `configs/ghalint.yaml`
- Bundled markdownlint config: `configs/.markdownlint*.yaml`
- Bundled textlint config: `configs/textlintrc.yaml`, `configs/.textlint/`
- The sample `scripts/greeting.sh` and its tests

> [!NOTE]
> No lint configs are bundled. To use these runners, place the following global config files
> (`${XDG_CONFIG_HOME}` defaults to `~/.config`):
>
> - `${XDG_CONFIG_HOME}/linters/markdownlint/.markdownlint-cli2.yaml`
> - `${XDG_CONFIG_HOME}/linters/textlint/textlintrc.yaml`
> - `${XDG_CONFIG_HOME}/jactionlint/jactionlint.yaml`
> - `${XDG_CONFIG_HOME}/linters/ghalint/ghalint.yaml`

### Dependencies and Requirements

- pnpm 12 or later is required (`packageManager: pnpm@12.14.0`)
- Updated dependencies such as cspell, textlint, and markdown-it
- Added `@commitlint/config-conventional`
- Package metadata updated for agla-doc-tools (version 0.3.0, repository URL, description)
