# Roadmap

MCP Git Enhanced focuses on repository inspection workflows that reduce open-source maintainer overhead.

## Current Scope

- Diff analysis for working tree, staged changes, branches, commits, and paths.
- Commit history review with author, date, branch, path, and stat filters.
- Branch listing, branch comparison, and cleanup suggestions.
- Repository status summaries.
- Single-commit analysis for review and release preparation.

## Near-Term Priorities

1. PR review summaries
   - Add a higher-level tool that combines branch comparison, diff statistics, and changed-file risk hints.
   - Keep the output grounded in Git data so maintainers can verify the summary quickly.

2. Release note support
   - Add a release-range helper for changes between tags or commits.
   - Produce maintainer-editable notes grouped by feature, fix, documentation, and maintenance.

3. Repository health report
   - Summarize stale branches, recent commit activity, large diffs, untracked files, and local drift from the base branch.
   - Keep recommendations read-only and explicit.

4. Safer output handling
   - Add configurable output size limits.
   - Add warnings when diffs appear to include secrets or local environment files.

5. Packaging and registry polish
   - Publish the npm package.
   - Keep MCP registry metadata current.
   - Maintain release tags and changelog entries for every public release.

## Maintainer Workflow Goals

- Faster first-pass PR review.
- Better issue triage from repository history.
- Cleaner release preparation.
- Safer assistant access to Git context.
- Lower friction for contributors adding new focused Git tools.

## Non-Goals

- Replacing GitHub review, CI, or maintainer judgment.
- Running arbitrary shell commands.
- Mutating repositories by default.
- Automating destructive Git actions such as force-push, reset, branch deletion, or rebase.
