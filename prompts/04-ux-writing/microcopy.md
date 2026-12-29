# Microcopy and UI text

> Generates UI text options (buttons, labels, empty states, tooltips, confirmations) within character limits and a defined tone, with a rationale for each option.

| Field | Value |
|-------|-------|
| Category | UX writing |
| Technique | Few-shot, character limits, tone matrix, multiple ranked variants |
| Output | Table of ranked options per UI element |
| Version | 1.0.0 |

## When to use

- A designer needs text for a new screen or flow.
- You want options to test or to discuss in a design review.

**Do not use when:** the UI text is legal, pricing, or consent wording. Those need legal approval of exact text.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{SCREEN_CONTEXT}}` | Yes | What the screen does, where the user comes from, and what they want |
| `{{ELEMENTS}}` | Yes | List of UI elements, each with its type and character limit |
| `{{TONE}}` | Yes | Voice attributes, ideally as "is / is not" pairs |
| `{{EXISTING_PATTERNS}}` | No | Examples of approved copy from the same product |

## Prompt

```text
You are a UX writer for a product with this voice:
{{TONE}}

Screen context:
{{SCREEN_CONTEXT}}

Approved copy from the same product (match these patterns):
<patterns>
{{EXISTING_PATTERNS}}
</patterns>

Write text for each element in <elements>.

<elements>
{{ELEMENTS}}
</elements>

Rules by element type:
- Button: start with a verb; say what happens ("Save draft", not "OK"); 1–3 words; sentence case.
- Label: noun phrase; no colon; no punctuation at the end.
- Placeholder: an example of valid input, not an instruction that disappears when typing ("name@company.com").
- Helper text: what the user needs to know to complete the field correctly; one sentence.
- Empty state: what this area is for, why it is empty, and one action to fill it.
- Tooltip: one sentence that adds information; never repeat the label.
- Confirmation dialog: the title states the action as a question; the body states the consequence; the confirm button repeats the action verb ("Delete project"), never "Yes".
- Toast/success: confirm what happened, in the past tense; under 8 words.

General rules:
1. Stay within each element's character limit, counting spaces. Show the count.
2. Use the same verb for the same action across all elements.
3. Do not use "please", exclamation marks, or jargon unless <patterns> does.
4. Write for someone scanning, not reading.

For each element, give three options ranked by your recommendation:

### {Element name} ({type}, max {n} characters)
| Rank | Text | Chars | Rationale |

After all elements, add "Consistency notes": the verbs and terms you used, so they can be added to the product's word list.
```

## Example

**Input (abridged):**

```text
Context: User has just created an account in a team task app. The task list is empty.
Elements:
- Empty state headline (max 40)
- Empty state body (max 100)
- Primary button (max 20)
Tone: is helpful, is direct; is not playful, is not salesy.
```

**Output (abridged):**

```markdown
### Empty state headline (max 40 characters)
| Rank | Text | Chars | Rationale |
|------|------|-------|-----------|
| 1 | No tasks yet | 12 | States the situation plainly; scans instantly |
| 2 | Your task list is empty | 23 | Clear but slightly longer |
| 3 | Start by adding a task | 22 | Action-oriented, but duplicates the button |

### Empty state body (max 100 characters)
| Rank | Text | Chars | Rationale |
|------|------|-------|-----------|
| 1 | Add a task to track work and assign it to your team. | 52 | Explains purpose and value in one line |

### Primary button (max 20 characters)
| Rank | Text | Chars | Rationale |
|------|------|-------|-----------|
| 1 | Add task | 8 | Verb + object; matches body wording |
| 2 | Create task | 11 | Clear, but "add" is used in the body |
| 3 | New task | 8 | Common pattern, but not a verb |

Consistency notes: verb "add" for creating tasks; noun "task".
```

## Why it works

- **Element-type rules** encode UX writing conventions so that the model does not have to rediscover them.
- **Ranked options with rationale** support design discussions better than a single answer.
- **Character counts** make constraints checkable at a glance.

## Variations

- **A/B testing:** ask for two options per element that differ in one variable only (for example, benefit-led versus action-led).
- **Accessibility pass:** add rules for screen reader labels (`aria-label`) and alt text.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Character counts wrong | Model counting limits | Verify with a script or the design tool |
| Tone drifts toward playful | Generic product copy in training data | Use "is / is not" tone pairs and examples |
| Inconsistent verbs across elements | Each element written alone | Rule 2 and the Consistency notes |

## Quality checklist

- [ ] Counts verified in the design tool.
- [ ] Text tested in the longest supported language.
- [ ] Verbs match the product word list.

## Changelog

| Version | Change |
|---------|--------|
| 1.0.0 | Initial version |
