# README generator

> Produces a README for a code repository from its file tree, manifest, and key source files, and lists what a maintainer must still supply.

| Field | Value |
|-------|-------|
| Category | Documentation |
| Technique | Context extraction, gap flagging, audience-ordered sections |
| Output | `README.md` |
| Version | 1.1.0 |

## When to use

- An internal or open-source repository has no README, or an outdated one.
- You inherit a codebase and need a first-pass orientation document.

**Do not use when:** the project needs full user documentation. A README is an entry point, not a manual.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{REPO_NAME}}` | Yes | Repository name |
| `{{FILE_TREE}}` | Yes | Output of `tree -L 2` or similar |
| `{{MANIFEST}}` | Yes | `package.json`, `pyproject.toml`, `go.mod`, `pom.xml`, or equivalent |
| `{{KEY_FILES}}` | No | Entry point, config example, or main module |
| `{{AUDIENCE}}` | Yes | "Open-source contributors", "internal platform engineers", and so on |

## Prompt

```text
You are documenting the repository {{REPO_NAME}} for {{AUDIENCE}}. A reader landing on the README wants to answer three questions in this order: What is this? Can I run it? How do I contribute or get help?

<file_tree>
{{FILE_TREE}}
</file_tree>

<manifest>
{{MANIFEST}}
</manifest>

<key_files>
{{KEY_FILES}}
</key_files>

Rules:
1. Derive facts only from the material above. Take language, runtime version, dependencies, scripts, and license from the manifest and file tree.
2. When you infer something from indirect evidence (for example, a Dockerfile implies container support), say so in the Maintainer checklist.
3. When a section needs facts you do not have, write the section heading and [TBD: <what is needed>].
4. Copy commands exactly from scripts in the manifest. Do not invent scripts.
5. Keep the opening description to two sentences: what the project does, and for whom.
6. Do not add badges, emojis, or claims about quality or performance.

Output this structure:

# {{REPO_NAME}}
{Two-sentence description.}

## Features
## Requirements
## Installation
## Usage
## Configuration
{Table of environment variables or config keys, if found.}
## Project structure
{Annotated tree of top-level folders only.}
## Development
{How to run tests, lint, and build, from manifest scripts.}
## Contributing
## License

After the README, output a separate section:

## Maintainer checklist
- Every [TBD] item.
- Every inference you made, and the evidence for it.
- Anything that looks inconsistent, for example a script that references a missing file.
```

## Example

**Input (abridged):**

```text
<file_tree>
.
├── src/
│   ├── cli.ts
│   └── parser/
├── test/
├── Dockerfile
├── .env.example
└── package.json
</file_tree>
<manifest>
{"name":"logsift","bin":{"logsift":"dist/cli.js"},"engines":{"node":">=20"},
 "scripts":{"build":"tsc","test":"vitest run","lint":"eslint src"},"license":"Apache-2.0"}
</manifest>
```

**Output (abridged):**

```markdown
# logsift

logsift is a command-line tool that [TBD: what it does with logs]. It is for [TBD: intended users].

## Requirements
- Node.js 20 or later

## Installation
[TBD: install method, for example npm install -g logsift]

## Development
npm run build   # compile TypeScript
npm test        # run tests with Vitest
npm run lint    # lint src/

## License
Apache License 2.0

## Maintainer checklist
- Purpose of the tool is not stated anywhere; supply a one-line description.
- Inferred container support from `Dockerfile`; confirm whether Docker is a supported install path.
- `.env.example` exists but was not supplied; add its keys to Configuration.
```

## Why it works

- **The three reader questions** determine section order, which is the most common structural flaw in hand-written READMEs.
- **Separating inference from fact** in the checklist lets a maintainer verify quickly instead of rereading everything.
- **Rule 4** prevents the most damaging README error: commands that do not exist.

## Variations

- **Internal service:** add sections for "Owners", "On-call", "Dashboards", and "Dependencies on other services".
- **Library:** replace Usage with "Quick start" showing the smallest working import and call.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Generic feature list | Model guesses from the name | Supply the main module in `{{KEY_FILES}}` |
| Install via package registry that is not published | Pattern from other projects | Rule 4; check the registry |

## Quality checklist

- [ ] Every command was run in a clean environment.
- [ ] The Maintainer checklist is empty or tracked as issues.
- [ ] The license matches the `LICENSE` file.

## Changelog

| Version | Change |
|---------|--------|
| 1.1.0 | Split inferences into the Maintainer checklist |
| 1.0.0 | Initial version |
