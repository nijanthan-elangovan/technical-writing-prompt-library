# Technical Writing Prompt Library

A curated, tested collection of prompts for documentation work: drafting, editing, reviewing, and maintaining technical content with large language models (LLMs).

Each prompt is written as a reusable asset, not a one-off chat message. Every entry documents its purpose, audience, required inputs, expected output, the prompting technique it relies on, a worked example, and the ways it is known to fail.

## Who this is for

- Technical writers who want repeatable, reviewable LLM workflows.
- Developers and product managers who write documentation occasionally.
- Documentation teams building a shared toolkit with consistent quality.

## Library at a glance

| # | Prompt | Category | Primary technique |
|---|--------|----------|-------------------|
| 01 | [API reference generator](prompts/01-documentation/api-reference-generator.md) | Documentation | Structured output, schema grounding |
| 02 | [Release notes writer](prompts/01-documentation/release-notes-writer.md) | Documentation | Classification, audience segmentation |
| 03 | [Task-based procedure writer](prompts/01-documentation/procedure-writer.md) | Documentation | Constraint lists, DITA task model |
| 04 | [Troubleshooting guide builder](prompts/01-documentation/troubleshooting-guide.md) | Documentation | Symptom–cause–resolution decomposition |
| 05 | [README generator](prompts/01-documentation/readme-generator.md) | Documentation | Context extraction, gap flagging |
| 06 | [Style guide enforcer](prompts/02-editing/style-guide-enforcer.md) | Editing | Rule injection, tracked-change output |
| 07 | [Plain-language rewriter](prompts/02-editing/plain-language-rewriter.md) | Editing | Readability targets, before/after pairs |
| 08 | [Simplified Technical English converter](prompts/02-editing/ste-converter.md) | Editing | Controlled-language constraints |
| 09 | [Terminology consistency checker](prompts/02-editing/terminology-checker.md) | Editing | Extraction, JSON output |
| 10 | [Docstring and code comment writer](prompts/03-developer-docs/docstring-writer.md) | Developer docs | Few-shot, language conventions |
| 11 | [Changelog from commits](prompts/03-developer-docs/changelog-from-commits.md) | Developer docs | Filtering, grouping, Keep a Changelog |
| 12 | [Error message writer](prompts/03-developer-docs/error-message-writer.md) | Developer docs | Pattern templates, multiple variants |
| 13 | [Microcopy and UI text](prompts/04-ux-writing/microcopy.md) | UX writing | Character limits, tone matrix |
| 14 | [Information architecture audit](prompts/05-content-strategy/ia-audit.md) | Content strategy | Step-by-step analysis, rubric scoring |
| 15 | [Documentation gap analysis](prompts/05-content-strategy/gap-analysis.md) | Content strategy | Comparative analysis, prioritization |
| 16 | [Audience persona builder](prompts/05-content-strategy/persona-builder.md) | Content strategy | Evidence-based synthesis |
| 17 | [Technical accuracy reviewer](prompts/06-review-qa/technical-accuracy-review.md) | Review and QA | Adversarial review, severity levels |
| 18 | [Docs-as-tests validator](prompts/06-review-qa/docs-test-plan.md) | Review and QA | Executable step verification |
| 19 | [Localization readiness review](prompts/07-localization/l10n-readiness.md) | Localization | Checklist evaluation, i18n rules |
| 20 | [SME interview planner](prompts/08-knowledge-capture/sme-interview-planner.md) | Knowledge capture | Question design, follow-up branching |
| 21 | [Meeting notes to knowledge base article](prompts/08-knowledge-capture/notes-to-kb-article.md) | Knowledge capture | Transformation, fact separation |

## Repository structure

```text
.
├── README.md                     You are here
├── CONTRIBUTING.md               How to add or change a prompt
├── templates/
│   └── prompt-template.md        Required structure for every prompt
├── guides/
│   ├── prompt-anatomy.md         The building blocks used across the library
│   └── evaluation-rubric.md      How prompts are tested and scored
└── prompts/
    ├── 01-documentation/
    ├── 02-editing/
    ├── 03-developer-docs/
    ├── 04-ux-writing/
    ├── 05-content-strategy/
    ├── 06-review-qa/
    ├── 07-localization/
    └── 08-knowledge-capture/
```

## How to use a prompt

1. Open the prompt file and read **When to use** and **Inputs** first.
2. Copy the block under **Prompt**.
3. Replace every `{{VARIABLE}}` with your content. Leave no placeholder unfilled; an empty variable is the most common cause of vague output.
4. Paste the result into your LLM of choice.
5. Check the output against the **Quality checklist** in the same file before you use it.

The prompts are model-agnostic. They use plain Markdown and XML-style tags such as `<source>` to separate instructions from content, a convention that most current models handle well.

## Design principles

- **Grounded, not generated.** Prompts instruct the model to work only from the supplied source and to flag gaps instead of inventing facts. Documentation that is fluent but wrong is worse than no documentation.
- **One job per prompt.** Drafting, editing, and reviewing are separate prompts. Chaining small prompts gives more control than one large prompt.
- **Explicit output contracts.** Each prompt defines the output format, so results are predictable and easy to diff, review, or parse.
- **Human in the loop.** Every prompt ends with a quality checklist. The writer stays accountable for the final content.
- **Documented failure modes.** Knowing how a prompt breaks is as useful as knowing how it works.

## Chaining prompts into workflows

Several prompts are designed to feed each other:

| Workflow | Chain |
|----------|-------|
| New feature documentation | 20 SME interview planner → 21 Notes to KB article → 03 Procedure writer → 17 Accuracy reviewer → 06 Style enforcer |
| Release cycle | 11 Changelog from commits → 02 Release notes writer → 19 Localization readiness |
| Docs overhaul | 16 Persona builder → 14 IA audit → 15 Gap analysis |
| API launch | 01 API reference generator → 12 Error message writer → 18 Docs-as-tests validator |

## License

Released under the [MIT License](LICENSE).
