# Changelog

All notable changes to this repository are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions are repository
tags (`vX.Y.Z`). Module-internal versions are noted in the entries.

## [Unreleased]

### Added

- `.gitattributes` pinning text files to LF in the repository and in every working tree, so the SHA-256 seals over the `lab-context-distillation-wx` contract bundle survive a Windows checkout made with the Git for Windows default (`core.autocrlf=true`).
- CI runs `repository-layout`, `lab-context-distillation-wx` and `lab-ontology` on `windows-latest` as well as `ubuntu-latest`.

### Fixed

- `lab-context-distillation-wx` — `wechat4.schema.open_readonly` is a closing context manager. Used directly, `sqlite3.Connection` only scopes a transaction and never closes the handle, so each of the five call sites in `wechat4/schema.py` and `wechat4/mapping.py` leaked an open read-only handle per snapshot database; on Windows that kept the snapshot file locked.
- `lab-context-distillation-wx` — the WeChat 4.x snapshot receipt records `relative_path` with `as_posix()` instead of the native separator, so the receipt no longer differs between platforms.
- `lab-context-distillation-wx` — `pcd.py` pins stdout and stderr to UTF-8. `emit()` serialises with `ensure_ascii=False`, so on a console code page that is not UTF-8 the JSON was written in the local encoding and could not be read back as UTF-8.

### Changed

- `lab-context-distillation-wx` tests pin `encoding="utf-8"` on every text read and write and on the CLI subprocess helpers, close two throwaway SQLite connections, import their sibling fixture module directly instead of through a `tests` package, and mark the private-permission expectations POSIX-only, matching the `os.name != "nt"` gates already present in `wechat4/crypto.py` and `pipeline.py`.
- `tests/test_lab_ontology_layout.py` asserts that `lab-ontology/vault/AGENTS.md` is recorded as a symlink in the git index rather than materialised as one in the working tree, which a Windows checkout without symlink support cannot do.

## [0.1.0] - 2026-08-23

First catalogued release.

### Added

- `lab-ontology` — the agent knowledge system: Obsidian vault skeleton, `agent-knowledge` MCP gateway (package 1.6.0, 13 `knowledge_*` tools), schema pack `agent-decision-memory` 1.1.1, vault validator, graph sync and index-scope guards, with module README, architecture and setup docs.
- `lab-context-distillation-wx` — deterministic local pipeline for evidence-bounded personal context from WeChat 4.x data (module v2.0.1; renamed from `lab-context-distillation`).
- `lab-life-reviewer` — interview-led life review with Raw/handoff artifacts (renamed from `life-review`).
- `lab-knowledge-retrospective` — distils finished work into evidence-bounded conclusions.
- `lab-knowledge-intake` — proposal-gated entry point into the knowledge base.
- Root catalog README with overview diagram, per-module status, `CONTRIBUTING.md`, `tests/` layout and public-boundary tests, single CI workflow.

### Changed

- Repository-wide license is now PolyForm Noncommercial License 1.0.0; module `LICENSE.md` files point to the root.
- `lab-ontology` gateway defaults `GBRAIN_BIN` to `~/.bun/bin/gbrain` and reads smoke-test cases from `smoke-cases.json` (differences from the author's local vault are listed in the module README, Provenance).

### Removed

- `docs/superpowers/` planning records at the root and inside the wx module.
