# API reference generator

> Turns an OpenAPI fragment, route handler, or rough engineering notes into a consistent, developer-ready reference entry for one endpoint.

| Field | Value |
|-------|-------|
| Category | Documentation |
| Technique | Structured output, schema grounding, gap flagging |
| Output | Markdown reference page for one endpoint |
| Version | 1.2.0 |

## When to use

- A new endpoint ships and needs a reference page that matches existing pages.
- Existing reference pages are inconsistent and need to be normalized one by one.

**Do not use when:** you need a conceptual guide or tutorial. Reference describes; it does not teach. Use [Procedure writer](procedure-writer.md) instead.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{PRODUCT_NAME}}` | Yes | Name of the API or product |
| `{{AUDIENCE}}` | Yes | Who calls this endpoint, for example "backend developers at partner banks" |
| `{{SOURCE}}` | Yes | OpenAPI YAML/JSON, handler code, or engineering notes |
| `{{AUTH_SCHEME}}` | No | How requests are authenticated, if not in the source |
| `{{EXAMPLE_LANGUAGE}}` | No | Language for the code sample. Default: cURL |

## Prompt

```text
You are a senior API documentation writer for {{PRODUCT_NAME}}. Your readers are {{AUDIENCE}}. They scan reference pages to find one fact quickly; they do not read top to bottom.

Write a reference entry for the single endpoint described in <source>.

<source>
{{SOURCE}}
</source>

Authentication, if not described in the source: {{AUTH_SCHEME}}
Code sample language: {{EXAMPLE_LANGUAGE}}

Rules:
1. Use only facts stated in <source>. If a fact is needed but missing, write [TBD: <what is missing>] in its place. Never guess types, defaults, limits, or status codes.
2. Begin the summary with a verb in the third person: "Retrieves", "Creates", "Deletes".
3. Describe each parameter in one sentence. State the type, whether it is required, the default, and allowed values or range when the source gives them.
4. Use realistic example values that match each parameter's type and format, never "string" or "foo".
5. List only the response codes that the source defines. For each error code, state the most likely cause and how to fix it.
6. Use the present tense and the second person ("you").
7. Do not add marketing language, opinions, or information about other endpoints.

Output exactly this structure in Markdown and nothing else:

## {METHOD} {path}

{One-sentence summary.}

{Optional second paragraph: important behavior, side effects, idempotency, or rate limits.}

### Authentication

### Path parameters
| Name | Type | Required | Description |

### Query parameters
| Name | Type | Required | Default | Description |

### Request body
{Table of fields, then a JSON example.}

### Example request
{Code block in the requested language.}

### Response
{Status code for success, table of fields, then a JSON example.}

### Errors
| Status | Code | Cause | Resolution |

### Open questions
{Bulleted list of every [TBD] item, so a reviewer can resolve them in one pass. Write "None" if there are none.}

Omit a section only if it cannot apply (for example, no request body on a GET). Never omit Open questions.
```

## Example

**Input (abridged):**

```yaml
/v2/invoices/{invoice_id}/void:
  post:
    summary: void invoice
    parameters:
      - name: invoice_id
        in: path
        required: true
        schema: { type: string, pattern: "^inv_[a-z0-9]{12}$" }
    requestBody:
      content:
        application/json:
          schema:
            properties:
              reason: { type: string, maxLength: 500 }
    responses:
      "200": { description: voided invoice object }
      "409": { description: invoice already paid }
```

**Output (abridged):**

```markdown
## POST /v2/invoices/{invoice_id}/void

Voids an open invoice so that it can no longer be paid.

### Path parameters
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `invoice_id` | string | Yes | ID of the invoice to void, in the format `inv_` followed by 12 lowercase letters or digits. Example: `inv_8f3k2m9q1z7x`. |

### Request body
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `reason` | string | [TBD: required or optional?] | Reason for voiding the invoice. Maximum 500 characters. |

### Errors
| Status | Code | Cause | Resolution |
|--------|------|-------|------------|
| 409 | [TBD: error code string] | The invoice is already paid. | Issue a refund instead of voiding the invoice. |

### Open questions
- Authentication scheme for this endpoint.
- Whether `reason` is required.
- Error code string returned with the 409 response.
- Fields of the voided invoice object in the 200 response.
```

## Why it works

- **The audience statement** ("they scan... to find one fact") drives terse, table-first output.
- **Rule 1 and the Open questions section work together.** The model gets a legitimate place to put uncertainty, so it does not hide it in plausible-sounding text.
- **A fixed skeleton** makes every generated page structurally identical, which keeps a reference set consistent even when many people generate pages.

## Variations

- **Batch mode:** supply a full OpenAPI file and add "Repeat the structure for each operation, separated by `---`". Works best for fewer than 10 operations; beyond that, run per endpoint.
- **House style:** append your style guide inside `<style_guide>` tags and add rule 8: "Follow <style_guide>; it overrides these rules where they conflict."
- **SDK reference:** replace "endpoint" with "method" and the parameter tables with a signature block.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Invents common errors such as 401 or 429 | The model "knows" most APIs return them | Rule 5 limits codes to the source; confirm during review |
| Example values break the stated pattern | Pattern regex not checked | Add: "Check each example value against its pattern before you output it." |
| Summary repeats the path ("Voids invoice void") | Weak source summary | Supply one sentence of engineering context in `{{SOURCE}}` |

## Quality checklist

- [ ] Every `[TBD]` is resolved or listed for the SME.
- [ ] The example request runs against a test environment.
- [ ] Response codes match the implementation, not only the spec.
- [ ] Terminology matches the rest of the reference set.

## Changelog

| Version | Change |
|---------|--------|
| 1.2.0 | Added Open questions section |
| 1.1.0 | Added `{{EXAMPLE_LANGUAGE}}` |
| 1.0.0 | Initial version |
