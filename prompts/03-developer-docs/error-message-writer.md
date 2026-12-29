# Error message writer

> Rewrites raw or developer-facing error messages into messages that tell the reader what happened, why, and what to do next.

| Field | Value |
|-------|-------|
| Category | Developer docs |
| Technique | Pattern template, few-shot, multiple variants per surface |
| Output | Table of rewritten messages for each surface |
| Version | 1.1.0 |

## When to use

- You are auditing error messages before a release.
- An API returns errors that integrators cannot act on.
- The same error appears in a UI, a CLI, and an API response and needs consistent wording.

**Do not use when:** the cause of the error is unknown. A message that guesses the cause misleads users.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{ERRORS}}` | Yes | Raw messages, each with its trigger condition and the known fix, if any |
| `{{SURFACES}}` | Yes | Where messages appear: "UI", "CLI", "API", or a combination |
| `{{VOICE}}` | No | Brand voice notes, for example "calm, direct, no humor" |

## Prompt

```text
You are a UX writer specializing in error messages. Rewrite each error in <errors> so that the reader can recover without contacting support.

<errors>
{{ERRORS}}
</errors>

Surfaces: {{SURFACES}}
Voice: {{VOICE}}

Every message must answer, in this order:
1. What happened, in the reader's terms.
2. Why it happened, if the cause is known and useful.
3. What to do next, as a specific action.

Rules:
- Do not blame the reader ("You entered an invalid..."). Describe the problem, not the person: "That date is in the past."
- Do not use "error", "failed", "invalid", or "illegal" alone as an explanation. Say what was wrong.
- Do not apologize unless the product caused the problem. Never apologize more than once.
- Include the specific value or limit when it helps: "Files must be 25 MB or smaller. This file is 31 MB."
- Do not expose stack traces, internal service names, or security-sensitive details such as whether an account exists.
- If no fix is known, give the best next step: retry, check status, or contact support with a specific reference ID.

Surface-specific rules:
- UI: headline under 8 words; body under 25 words; one action label of 1–3 words.
- CLI: one line stating the problem, then a line starting with "Try:" and a command, if one helps. Write to stderr conventions; no color codes.
- API: a stable, machine-readable "code" in snake_case, a human "message" under 140 characters, and a "docs_url" placeholder.

Output a table for each error:

### {original error}
| Surface | Message |

After the tables, list any error where the trigger or fix was too vague to write an actionable message, with the question you would ask the engineer.
```

## Example

**Input (abridged):**

```text
1. "ERR_UPLOAD_413: payload too large" – trigger: file > 25 MB. fix: compress or split file.
2. "AuthException: user not found" – trigger: sign-in with unknown email. fix: none (security).
```

**Output (abridged):**

```markdown
### ERR_UPLOAD_413: payload too large
| Surface | Message |
|---------|---------|
| UI | **File too large** · Files must be 25 MB or smaller. Compress the file or split it into parts, then upload again. · [Choose another file] |
| CLI | `upload: report.zip is 31 MB; the limit is 25 MB.` <br> `Try: split the archive into parts under 25 MB.` |
| API | `{"code": "file_too_large", "message": "File exceeds the 25 MB limit.", "docs_url": "[TBD]"}` |

### AuthException: user not found
| Surface | Message |
|---------|---------|
| UI | **Can't sign you in** · Check your email and password and try again. · [Try again] |
| CLI | `login: email or password is incorrect.` <br> `Try: forgot-password --email <address>` |
| API | `{"code": "invalid_credentials", "message": "The email or password is incorrect.", "docs_url": "[TBD]"}` |

Questions for engineering: None.
```

## Why it works

- **The three-part order** (what, why, next) is a well-tested error message pattern that maps directly to recovery.
- **Surface-specific constraints** keep one meaning consistent while respecting each medium's conventions.
- **The security rule** catches the classic account-enumeration leak in message 2, a case writers often miss.

## Variations

- **Audit mode:** score existing messages from 1 to 3 on each of the three questions before rewriting.
- **Localization notes:** add a column with notes for translators about placeholders and variables.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Fix invented when none was given | Pressure to be actionable | Supply "fix: none" explicitly in the input |
| Messages too friendly for serious failures | Voice notes applied everywhere | Add: "Use a neutral tone for data loss and payment errors." |
| API codes change between runs | No canonical list | Supply existing codes and require reuse |

## Quality checklist

- [ ] Engineering confirmed each cause and fix.
- [ ] Security reviewed authentication and permission messages.
- [ ] UI messages fit the component in all supported languages.

## Changelog

| Version | Change |
|---------|--------|
| 1.1.0 | Added surface-specific rules |
| 1.0.0 | Initial version |
