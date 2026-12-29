# Evaluation rubric

A prompt is only as good as its worst reasonable output. This rubric describes how prompts in the library are tested before they are added or changed.

## Test set

Run each prompt against at least three inputs:

| Input type | Purpose |
|------------|---------|
| Typical | A realistic, complete input. Confirms the prompt does its job. |
| Sparse | An input with missing information. Confirms the prompt flags gaps instead of inventing facts. |
| Edge case | An unusually long, messy, or ambiguous input. Confirms the prompt degrades gracefully. |

Run each input at least twice to check consistency.

## Scoring

Score each output from 1 to 4 on five criteria.

| Criterion | 1 – Poor | 2 – Fair | 3 – Good | 4 – Excellent |
|-----------|----------|----------|----------|---------------|
| **Accuracy** | Contains invented or wrong facts | Minor inaccuracies | Accurate, small omissions | Accurate and complete relative to the source |
| **Grounding** | Fills gaps silently | Flags some gaps | Flags all gaps | Flags all gaps with a specific note of what is missing |
| **Format compliance** | Ignores the output format | Partly follows it | Follows it with minor drift | Follows it exactly on every run |
| **Audience fit** | Wrong level or tone | Inconsistent level | Right level, occasional jargon | Right level, terminology, and tone throughout |
| **Usability** | Needs a rewrite | Needs heavy editing | Needs light editing | Ready to publish after a factual check |

**Pass threshold:** an average of 3.0 or higher, with no score of 1 on Accuracy or Grounding.

## Results log

Record results in the pull request using this table:

```markdown
| Input | Run | Accuracy | Grounding | Format | Audience | Usability | Notes |
|-------|-----|----------|-----------|--------|----------|-----------|-------|
| Typical | 1 | 4 | 4 | 4 | 3 | 3 | One jargon term unexplained |
| Typical | 2 | 4 | 4 | 4 | 4 | 3 | |
| Sparse | 1 | 4 | 3 | 4 | 3 | 3 | Missed one TBD |
```

## Regression checks

When you change a prompt, re-run the previous test set as well as any new inputs. A change that fixes one case and breaks another is not an improvement.
