# Changelog from commits

> Turns `git log` output into a Keep a Changelog entry for developers, filtering noise and grouping changes by type.

| Field | Value |
|-------|-------|
| Category | Developer docs |
| Technique | Filtering, classification, normalization |
| Output | Markdown changelog entry |
| Version | 1.0.1 |

## When to use

- You maintain a library, SDK, or CLI and publish a `CHANGELOG.md`.
- Commit messages are inconsistent and you need a clean, versioned history.

**Do not use when:** your audience is non-technical customers. Use [Release notes writer](../01-documentation/release-notes-writer.md).

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{VERSION}}` | Yes | New version number, following semantic versioning |
| `{{DATE}}` | Yes | Release date, `YYYY-MM-DD` |
| `{{GIT_LOG}}` | Yes | Output of `git log --pretty=format:"%h %s" vPREV..HEAD` |
| `{{PREVIOUS_VERSION}}` | Yes | Previous version, used to check the semver bump |

## Prompt

```text
Create a changelog entry for version {{VERSION}}, released {{DATE}}, from the commits in <git_log>. Follow the Keep a Changelog 1.1.0 format. The readers are developers who depend on this project and need to know whether upgrading will affect their code.

<git_log>
{{GIT_LOG}}
</git_log>

Step 1 – Filter. Exclude commits that do not affect users of the project: merge commits, formatting, typo fixes in comments, CI and build configuration, test-only changes, and version bump commits. Keep dependency updates only if they change a minimum supported version or fix a security issue.

Step 2 – Classify each remaining commit into one Keep a Changelog section:
- Added: new features.
- Changed: changes to existing behavior.
- Deprecated: features that will be removed in a future release.
- Removed: features removed in this release.
- Fixed: bug fixes.
- Security: fixes for vulnerabilities.
Treat a commit as breaking if it uses "!" after the type, contains "BREAKING CHANGE", or removes or renames a public API.

Step 3 – Rewrite each entry:
1. Start with a past-tense verb or a noun phrase, consistent within the entry.
2. Name the affected public API, flag, or command in code formatting.
3. Combine commits that describe the same change.
4. Keep the short commit hash in parentheses at the end of each line.
5. Prefix breaking entries with "**BREAKING:**" and add one sentence on how to migrate if the commit message gives enough information; otherwise add [TBD: migration path].

Step 4 – Check the version. Compare {{PREVIOUS_VERSION}} and {{VERSION}}. If there are breaking changes but the major version did not increase (or minor version for 0.x), add a warning line at the top of your output.

Output only:

## [{{VERSION}}] - {{DATE}}
### Added
### Changed
### Deprecated
### Removed
### Fixed
### Security

Omit empty sections. Then a line "Filtered commits: <n>" followed by the list of filtered hashes and subjects inside an HTML comment, so reviewers can audit it.
```

## Example

**Input (abridged):**

```text
a1b2c3d feat(cli)!: rename --out to --output
e4f5a6b fix: handle empty config file without crashing
c7d8e9f chore(ci): cache node_modules
0a1b2c3 feat: add --json flag to status command
d4e5f6a docs: fix typo in comment
9f8e7d6 deps: bump yaml from 2.3.1 to 2.3.4 (CVE-2023-2251)
```

Previous version 2.4.0, new version 2.5.0.

**Output (abridged):**

```markdown
> ⚠️ Breaking change detected, but the major version did not increase (2.4.0 → 2.5.0). Consider releasing 3.0.0.

## [2.5.0] - 2027-01-20
### Added
- `--json` flag for the `status` command. (0a1b2c3)

### Changed
- **BREAKING:** Renamed the `--out` flag to `--output`. Replace `--out` with `--output` in your scripts. (a1b2c3d)

### Fixed
- Crash when the configuration file is empty. (e4f5a6b)

### Security
- Updated `yaml` to 2.3.4 to fix CVE-2023-2251. (9f8e7d6)

Filtered commits: 2
<!-- c7d8e9f chore(ci): cache node_modules | d4e5f6a docs: fix typo in comment -->
```

## Why it works

- **The semver check** turns the changelog step into a release-quality gate, catching an error that is expensive after publishing.
- **Hashes on every line** keep each claim traceable to its source.
- **The filtered list in an HTML comment** is invisible on the rendered page but available in review.

## Variations

- **Conventional Commits strict mode:** classify purely by commit type prefix for repositories that enforce it.
- **Monorepo:** add `{{PACKAGE}}` and filter commits by scope.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Breaking change missed | Commit message did not say so | Check API diff tools as well as the changelog |
| Fixes described as causes ("null check added") | Literal rewriting | Rule 3.1; describe the symptom that was fixed |

## Quality checklist

- [ ] Breaking changes cross-checked with an API diff.
- [ ] Filtered list contains nothing user-facing.
- [ ] Version number confirmed by the release owner.

## Changelog

| Version | Change |
|---------|--------|
| 1.0.1 | Clarified dependency filtering rule |
| 1.0.0 | Initial version |
