# Contributing

Thank you for improving the library. This guide explains how to add a new prompt or change an existing one.

## Before you start

- Search the [library table](README.md#library-at-a-glance) to confirm that no prompt already does the job. Extending a prompt is better than adding a near-duplicate.
- Read [Prompt anatomy](guides/prompt-anatomy.md) for the building blocks the library uses.

## Add a prompt

1. Copy [templates/prompt-template.md](templates/prompt-template.md) into the correct category folder under `prompts/`.
2. Name the file in lowercase kebab case, for example `api-reference-generator.md`.
3. Complete every section of the template. Do not delete a section; write "Not applicable" and a reason if a section does not apply.
4. Test the prompt against at least three different inputs, including one edge case. See [Evaluation rubric](guides/evaluation-rubric.md).
5. Add a row to the library table in [README.md](README.md).
6. Open a pull request. In the description, include the test inputs and a summary of the outputs.

## Change a prompt

- Increase the version number in the metadata table: patch (1.0.**1**) for wording, minor (1.**1**.0) for new variables or sections, major (**2**.0.0) when the output format changes.
- Add an entry to the prompt's **Changelog** section.
- Re-run the evaluation and note the score change in your pull request.

## Writing conventions

| Convention | Rule |
|------------|------|
| Variables | `{{UPPER_SNAKE_CASE}}`, defined in the Inputs table |
| Content blocks | Wrap supplied content in XML-style tags: `<source>`, `<style_guide>`, `<examples>` |
| Voice | Instructions in the imperative: "List each endpoint", not "You should list each endpoint" |
| Specificity | Give numbers instead of adjectives: "under 25 words", not "short" |
| Grounding | Tell the model what to do when information is missing |
| Spelling | US English |

## Review criteria

Reviewers check that a new or changed prompt:

- Produces a usable result on the first run for the documented inputs.
- Does not invent facts that are absent from the source.
- Defines its output format clearly enough that two runs are structurally identical.
- Has a worked example that a reader can reproduce.
