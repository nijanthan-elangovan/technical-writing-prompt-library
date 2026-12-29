# Simplified Technical English converter

> Converts procedural or descriptive text into ASD-STE100 Simplified Technical English for maintenance, safety, or translation-heavy documentation.

| Field | Value |
|-------|-------|
| Category | Editing |
| Technique | Controlled-language constraints, rule-by-rule self-check |
| Output | STE-compliant text plus a deviation report |
| Version | 1.0.0 |

## When to use

- Maintenance, operations, or safety procedures where misunderstanding causes harm.
- Content that will be translated into many languages or read by non-native speakers.

**Do not use when:** you need certified STE compliance. The official STE dictionary of approved words is extensive, and a model cannot verify every word against it. Use this prompt for a first pass, then check with an STE checker tool.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{TEXT_TYPE}}` | Yes | "Procedure" or "Description" |
| `{{SOURCE}}` | Yes | The text to convert |
| `{{TECHNICAL_NAMES}}` | No | Approved technical names and verbs for your domain (part names, tools) |

## Prompt

```text
Convert the text in <source> into Simplified Technical English (STE), following the main writing rules of ASD-STE100. The text type is {{TEXT_TYPE}}.

<source>
{{SOURCE}}
</source>

Approved technical names and technical verbs for this domain (use them as given):
{{TECHNICAL_NAMES}}

Apply these rules:
1. Procedural sentences: no more than 20 words. Descriptive sentences: no more than 25 words.
2. Write one instruction per sentence, unless two actions must be done at the same time.
3. Use the imperative (command) form for instructions.
4. Use the active voice. Use the passive only in descriptive text when the agent is unknown.
5. Use only the simple tenses: simple present, simple past, simple future.
6. Use one word for one meaning, and one meaning for one word. Use the most basic, common meaning of each word.
7. Use verbs, not nouns made from verbs ("Examine the unit", not "Do an examination of the unit").
8. Do not use the -ing form of a verb except in technical names.
9. Write warnings and cautions as a clear command, followed by the reason in a separate sentence.
10. Do not use contractions, phrasal verbs that have a single-verb alternative, or idioms.
11. Use articles ("the", "a") and demonstratives where they help clarity. Do not drop them to shorten a sentence.
12. Paragraphs in descriptive text: no more than six sentences.

Output three parts:

### STE text
{Converted text. Number procedural steps.}

### Deviation report
| Line | Rule | Issue | Why it remains |
List any place you could not comply fully, for example a required technical name that contains an -ing form.

### Words to verify
A list of non-technical words you used that may not be in the STE approved dictionary, with a suggested approved alternative where you know one.
```

## Example

**Input (abridged):**

```text
Before you start removing the filter housing, make sure the pump has been switched off and wait for the pressure to drop, as residual pressure could cause the housing to come off suddenly and injure you.
```

**Output (abridged):**

```markdown
### STE text
WARNING: MAKE SURE THAT THE PUMP IS OFF AND THAT THE PRESSURE IS ZERO BEFORE YOU REMOVE THE FILTER HOUSING. PRESSURE IN THE SYSTEM CAN PUSH THE HOUSING OFF AND CAUSE INJURY.

1. Set the pump switch to OFF.
2. Wait until the pressure gauge shows 0 bar. [Value not in source; confirm]
3. Remove the filter housing.

### Deviation report
| Line | Rule | Issue | Why it remains |
|------|------|-------|----------------|
| Step 2 | — | Gauge value "0 bar" added for a measurable check | Source said "wait for the pressure to drop"; confirm the target value with engineering |

### Words to verify
- "push" – check against the approved dictionary for this meaning.
```

## Why it works

- **Rules are stated, not referenced.** Writing out the core STE rules works far better than "use STE", because model recall of the standard is uneven.
- **The deviation report and word list** make the limits of an automated pass explicit, which is honest and keeps the human checker efficient.
- **Warning-first structure** (rule 9) follows STE safety conventions and is a common gap in source text.

## Variations

- **Description mode:** set `{{TEXT_TYPE}}` to "Description" for system overviews; the 25-word limit applies.
- **Compare mode:** add a column showing the original sentence beside each converted sentence.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Unapproved but common words used ("ensure", "check") | Model vocabulary | Words to verify list; run an STE checker |
| Measurable values invented to make steps concrete | Pressure to make steps precise | Treat any value not in the source as a query (as in the example) |
| Sentences split so far that meaning is lost | Over-application of rule 2 | Allow simultaneous actions in one sentence |

## Quality checklist

- [ ] An STE checker tool or certified STE reviewer checked the text.
- [ ] All warnings precede the steps they apply to.
- [ ] Any value not in the source is confirmed with engineering.

## Changelog

| Version | Change |
|---------|--------|
| 1.0.0 | Initial version |
