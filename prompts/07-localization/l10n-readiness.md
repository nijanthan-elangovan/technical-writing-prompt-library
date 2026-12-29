# Localization readiness review

> Checks source-language content for issues that raise translation cost or cause errors in other languages, and proposes source fixes before the content goes to translators.

| Field | Value |
|-------|-------|
| Category | Localization |
| Technique | Checklist evaluation, category tagging, source-side fixes |
| Output | Issue table, translator notes, and a readiness verdict |
| Version | 1.1.0 |

## When to use

- Before sending content or UI strings to a translation vendor.
- When building a writing standard for global English.

**Do not use when:** you need to review a translation itself. This prompt reviews the source.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{CONTENT}}` | Yes | Documentation text or UI strings (with keys) |
| `{{TARGET_LOCALES}}` | Yes | For example "de-DE, ja-JP, ar-SA, pt-BR" |
| `{{CONTENT_TYPE}}` | Yes | "Documentation" or "UI strings" |

## Prompt

```text
You are a localization engineer reviewing English source content before translation into {{TARGET_LOCALES}}. Content type: {{CONTENT_TYPE}}.

<content>
{{CONTENT}}
</content>

Check for these issue categories:

LANGUAGE
- L1 Idioms, metaphors, humor, or cultural references ("hit it out of the park").
- L2 Phrasal verbs with a simpler single verb ("set up" → "configure" where meaning allows).
- L3 Ambiguous pronouns or modifiers ("it", "this" with no clear referent).
- L4 Missing words that translators need: dropped articles, "that", or relative pronouns.
- L5 Long noun stacks ("user account password reset confirmation email").
- L6 Inconsistent terminology for the same concept.

STRINGS AND CODE (especially for UI strings)
- S1 Concatenated strings or sentence fragments assembled at runtime.
- S2 Placeholders without context, or placeholder order that assumes English grammar.
- S3 Plurals handled with "(s)" or by code instead of plural forms (ICU MessageFormat or equivalent).
- S4 Text embedded in images.
- S5 Strings that will likely exceed UI space when expanded (German and Finnish often need 30% more space; short strings can need much more).

FORMATS
- F1 Hard-coded dates, times, numbers, currencies, or units in a locale-specific format.
- F2 Layout or wording that assumes left-to-right reading (relevant for {{TARGET_LOCALES}} that include RTL languages).
- F3 Sorting, capitalization, or character assumptions that do not hold in other scripts.

CULTURE
- C1 Examples, names, addresses, phone numbers, or holidays that are specific to one country.
- C2 Colors, gestures, or symbols with different meanings in target markets.

Output:

### Issues
| # | Location (quote or key) | Category | Problem | Suggested source fix |

### Notes for translators
Items that should not be changed in source but need context for translators (product names, placeholders, character limits, tone).

### Verdict
READY, READY WITH FIXES, or NOT READY, with a one-sentence reason. Treat any S1, S2, or S3 issue in UI strings as blocking.
```

## Example

**Input (abridged):**

```text
welcome.title = "Hey {name}, let's get the ball rolling!"
files.count = "You have " + count + " file(s)"
trial.ends = "Your trial ends on 03/04/2027."
```

**Output (abridged):**

```markdown
### Issues
| # | Location | Category | Problem | Suggested source fix |
|---|----------|----------|---------|----------------------|
| 1 | welcome.title | L1 | Idiom "get the ball rolling" does not translate literally | "Welcome, {name}. Let's set up your workspace." |
| 2 | files.count | S1, S3 | Concatenated string; plural handled with "(s)" | `{count, plural, one {You have # file} other {You have # files}}` |
| 3 | trial.ends | F1 | Date is ambiguous (March 4 or 3 April) and locale-specific | "Your trial ends on {endDate}." Format `endDate` with the user's locale. |

### Notes for translators
- `{name}` is the user's first name; it may appear anywhere in the sentence.

### Verdict
NOT READY: `files.count` uses concatenation and a non-localizable plural.
```

## Why it works

- **Coded categories** (L1, S2, F1) make findings easy to count and to turn into writing guidelines.
- **Source-side fixes** reduce cost once instead of per language.
- **A clear blocking rule** for string construction issues reflects the fact that translators cannot fix them; engineers must.

## Variations

- **Pseudo-localization:** ask for each string expanded by 40% with accented characters to test UI layout.
- **Global English style guide:** ask the model to turn the most frequent issue categories into five style rules with examples.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Over-flags common phrasal verbs | Rule applied without judgment | Accept phrasal verbs that are standard in your termbase |
| Misses expansion issues | No UI width data | Supply character limits for each string |

## Quality checklist

- [ ] Blocking issues fixed by engineering.
- [ ] Translator notes included in the translation kit.
- [ ] Glossary sent with the content.

## Changelog

| Version | Change |
|---------|--------|
| 1.1.0 | Added blocking rule for string-construction issues |
| 1.0.0 | Initial version |
