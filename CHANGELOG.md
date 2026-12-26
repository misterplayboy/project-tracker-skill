# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.1.1] - 2026-12-26

### Fixed

- Correct the `Last Updated` date in `SKILL.md` (was 2026-06-07, inconsistent with the 1.1.0 release date).
- Clarify the optional `CLAUDE.md` integration in `SKILL.md`: scope it to the project-level `CLAUDE.md` only, require explicit user consent, and state that no system commands, system configuration, or system services are touched.

## [1.1.0] - 2026-12-12

### Added

- First public release of the `project-tracker` skill.
- Maintains `PROJECT_STATUS.md` with current plan, phases, next task, open issues, ideas and changelog.
- Enforces the `[⏳] -> [🔄] -> [✅]` phase flow and one active phase at a time.
- Supports `/project-tracker init|plan|update|status|add-issue|add-idea`.
- Adds a bilingual description and an English README for skills.sh discovery.
- Adds a Claude Code plugin manifest and marketplace manifest.
