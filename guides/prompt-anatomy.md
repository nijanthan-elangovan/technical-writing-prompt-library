# Prompt anatomy

Every prompt in this library is built from the same seven blocks. Not every prompt needs all seven, but the order is consistent so that prompts are easy to read, compare, and maintain.

```text
┌──────────────────────────────┐
│ 1. Role and context          │  Who the model is acting as, and why
│ 2. Task                      │  The single job to do
│ 3. Source material           │  Content to work from, in tags
│ 4. Rules and constraints     │  Style, scope, length, prohibitions
│ 5. Handling missing info     │  What to do when the source is silent
│ 6. Output format             │  The exact shape of the result
│ 7. Examples (optional)       │  One to three demonstrations
└──────────────────────────────┘
```

## 1. Role and context

A role sets vocabulary, judgment, and default assumptions. Make it specific and tie it to the reader.

| Weak | Strong |
|------|--------|
| You are a helpful writer. | You are a senior technical writer documenting a REST API for backend developers who integrate it into payment systems. |

The audience matters more than the persona. A role without an audience produces generic prose.

## 2. Task

State one task with a verb and an object. If you need to write "and then", consider splitting the prompt into a chain.

## 3. Source material

Separate content from instructions with XML-style tags:

```text
<source>
...pasted specification...
</source>
```

Tags prevent the model from treating content as instructions, make long prompts scannable, and let you refer to content by name ("Use only facts from `<source>`").

## 4. Rules and constraints

Write rules as a numbered list. Numbers let the model, and reviewers, refer to them.

- Prefer measurable rules: "Sentences under 25 words" rather than "concise".
- Say what to do, not only what to avoid: "Use 'select'" rather than "Don't use 'click on'".
- Put the most important rule first and repeat it in the output format if it is critical.

## 5. Handling missing information

This is the block most often left out, and the main cause of invented facts. Give the model an explicit, visible way to admit a gap:

```text
If the source does not state a value, write [TBD: <what is missing>]. Do not infer or invent it.
```

Bracketed markers are easy to search for before publishing.

## 6. Output format

Define the output as precisely as a contract. Options used in this library:

| Format | Use when |
|--------|----------|
| Markdown with fixed headings | Output goes straight into a docs site |
| JSON with a schema | Output feeds a script, spreadsheet, or another prompt |
| Table | Output is a comparison, audit, or list of findings |
| Tracked-change style (`~~old~~ **new**`) | A human must approve each edit |

## 7. Examples

Examples are the strongest signal in a prompt: the model copies their length, tone, and structure. Use them deliberately.

- One example sets the format. Two or three examples that differ show what may vary.
- Make examples realistic and of the same domain as the real input.
- Label them clearly so they are not mistaken for source content.

## Techniques index

| Technique | What it does | Prompts that use it |
|-----------|--------------|---------------------|
| Structured output | Forces a predictable shape | 01, 09, 14, 17 |
| Few-shot examples | Teaches by demonstration | 10, 12, 13 |
| Step-by-step analysis | Makes the model reason before it concludes | 14, 15, 17 |
| Controlled language | Restricts vocabulary and grammar | 08 |
| Classification | Sorts items into defined buckets | 02, 11 |
| Rubric scoring | Produces comparable, repeatable judgments | 14, 18 |
| Adversarial review | Asks the model to find faults, not confirm quality | 17, 18 |
| Gap flagging | Makes missing information visible | 01, 03, 05, 21 |
