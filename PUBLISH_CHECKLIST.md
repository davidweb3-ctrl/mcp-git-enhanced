# Publish Checklist

Use this checklist before publishing MCP Git Enhanced to npm, the MCP registry, or GitHub releases.

## Local Verification

- [ ] `npm ci`
- [ ] `npm run lint`
- [ ] `npm run format:check`
- [ ] `npm test`
- [ ] `npm run build`
- [ ] `npm audit`
- [ ] `npm pack --dry-run`

## Package Metadata

- [ ] `package.json` has the correct repository URL.
- [ ] `package.json` has the correct bugs URL.
- [ ] `package.json` has the intended package name: `@davidweb3-ctrl/mcp-git-enhanced`.
- [ ] `server.json` points to `io.github.davidweb3-ctrl/mcp-git-enhanced`.
- [ ] `mcp-registry.json` matches the npm package name and version.
- [ ] README installation instructions match the release state.

## npm Publish

Prerequisites:

- npm account access.
- Permission to publish `@davidweb3-ctrl/mcp-git-enhanced`.
- 2FA one-time password, if required.

Commands:

```bash
npm login
npm ci
npm run build
npm test
npm publish --access public
npm view @davidweb3-ctrl/mcp-git-enhanced
```

## MCP Registry Publish

Prerequisites:

- npm package is published.
- MCP publisher CLI is installed.
- GitHub authentication is available for the registry account.

Commands:

```bash
mcp-publisher login github
mcp-publisher publish
```

Verify:

```bash
curl "https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.davidweb3-ctrl/mcp-git-enhanced"
```

## GitHub Release

- [ ] Use a SemVer tag, such as `v1.0.2`.
- [ ] Release notes summarize user-visible changes.
- [ ] Release notes include verification status.
- [ ] Release notes mention dependency/security fixes when relevant.
- [ ] The latest release tag matches `CHANGELOG.md`.

Example:

```bash
git tag v1.0.2
git push origin v1.0.2
gh release create v1.0.2 --title "v1.0.2" --notes-file CHANGELOG.md
```

## Post-Release Maintenance

- [ ] Open or update roadmap issues.
- [ ] Confirm CI is passing on the release branch.
- [ ] Confirm `npm audit` is clean after publication.
- [ ] Confirm the README badge points to the current CI workflow.
- [ ] Confirm `SECURITY.md` reflects the supported version.
