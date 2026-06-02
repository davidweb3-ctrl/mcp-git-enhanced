# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.2] - 2026-06-02

### Added
- Security policy and supported-version guidance.
- Open-source roadmap focused on maintainer workflows.
- Codex for Open Source maintenance plan.
- GitHub issue templates, pull request template, and CODEOWNERS.
- Package metadata for repository, issues, homepage, and publish files.
- English launch and publish checklists aligned with the current tools.

### Changed
- Repositioned README around open-source maintenance workflows.
- Expanded CI to run lint, formatting checks, tests, build, and MCP smoke test.
- Updated the placeholder index test to use Jest consistently.
- Excluded test files from release builds and added a clean prebuild step.
- Updated TypeScript ESLint dependencies to resolve audit findings.
- Publish package metadata under the maintainer npm scope `@davidweb3-ctrl/mcp-git-enhanced`.
- Align README, examples, launch guide, publish checklist, and registry metadata with the published npm package.

## [1.0.0] - 2025-04-19

### Added
- Initial release of MCP Git Enhanced Server
- `git_diff` tool - Analyze code changes between commits, branches, or working directory
- `git_log` tool - Commit history analysis with filtering and statistics
- `git_branch` tool - Branch management with list, compare, and cleanup suggestions
- `git_status` tool - Comprehensive repository status overview
- `git_commit_analyze` tool - Detailed single commit inspection
- Full TypeScript support with strict mode
- MCP SDK integration
- Claude Code configuration example
- GitHub Actions CI workflow
- MIT License
- Comprehensive documentation and examples

[1.0.2]: https://github.com/davidweb3-ctrl/mcp-git-enhanced/releases/tag/v1.0.2
[1.0.0]: https://github.com/davidweb3-ctrl/mcp-git-enhanced/releases/tag/v1.0.0
