# MCP Git Enhanced Launch Guide

This guide covers the release path for MCP Git Enhanced.

## Release Status

| Item | Status | Notes |
| --- | --- | --- |
| Source release | Ready | Repository builds and tests locally. |
| npm package | Manual step | Requires npm account access and 2FA. |
| MCP registry metadata | Prepared | `server.json` and `mcp-registry.json` are included. |
| GitHub release | Needs cleanup | The public release should use a normal tag such as `v1.0.0`. |

## What This Server Does

MCP Git Enhanced exposes read-oriented Git inspection tools for maintainers and AI coding assistants:

- `git_diff`
- `git_log`
- `git_branch`
- `git_status`
- `git_commit_analyze`

It does not require a GitHub token. It runs against local repositories through Git.

## Pre-Release Verification

Run:

```bash
npm ci
npm run lint
npm run format:check
npm test
npm run build
npm audit
npm pack --dry-run
```

Expected result:

- Lint passes.
- Formatting check passes.
- Jest tests pass.
- TypeScript build succeeds.
- `npm audit` reports 0 vulnerabilities.
- The package contains only release files, not source tests or local caches.

## npm Publish

Prerequisites:

- npm account access.
- Permission to publish `@bountyclaw/mcp-git-enhanced`.
- 2FA one-time password if the account requires it.

Steps:

```bash
npm login
npm ci
npm run build
npm test
npm publish --access public
npm view @bountyclaw/mcp-git-enhanced
```

## MCP Registry Publish

Prerequisites:

- npm package has been published.
- MCP publisher CLI is installed.
- GitHub authentication is available for the registry account.

Steps:

```bash
mcp-publisher login github
mcp-publisher publish
```

Verify:

```bash
curl "https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.davidweb3-ctrl/mcp-git-enhanced"
```

## GitHub Release

Use a normal SemVer tag:

```bash
git tag v1.0.0
git push origin v1.0.0
gh release create v1.0.0 --title "v1.0.0" --notes-file CHANGELOG.md
```

If an older release uses a nonstandard tag, replace it with a standard tag before using the release as public evidence.

## Release Notes Checklist

- Mention new tools or changed tool behavior.
- Mention security-sensitive changes.
- Mention dependency security fixes.
- Link to verification commands.
- Link to `SECURITY.md` for vulnerability reporting.

## Community Launch Checklist

- Update README install instructions if npm is published.
- Confirm MCP registry metadata is current.
- Open roadmap issues for the next maintainer workflows.
- Mark the GitHub release as latest.
- Announce with a short maintainer-focused example, such as PR review or release-note drafting.
