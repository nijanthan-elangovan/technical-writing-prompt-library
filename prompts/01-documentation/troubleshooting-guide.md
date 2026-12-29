# Troubleshooting guide builder

> Builds a symptom-first troubleshooting article from support tickets, incident notes, or engineering knowledge.

| Field | Value |
|-------|-------|
| Category | Documentation |
| Technique | Symptom–cause–resolution decomposition, ordering by likelihood |
| Output | Markdown troubleshooting article |
| Version | 1.0.0 |

## When to use

- Support sees the same problem repeatedly and wants a self-service article.
- An incident review identified a failure mode that customers can resolve themselves.

**Do not use when:** the fix requires internal access. Write an internal runbook instead.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{PROBLEM_AREA}}` | Yes | Feature or area, for example "webhook delivery" |
| `{{AUDIENCE}}` | Yes | Who will troubleshoot: end user, admin, or developer |
| `{{SOURCE}}` | Yes | Tickets, incident notes, or SME notes |
| `{{ESCALATION_PATH}}` | Yes | How to get help when the article does not solve the problem |

## Prompt

```text
You are writing a troubleshooting article about {{PROBLEM_AREA}} for {{AUDIENCE}}. The reader arrives frustrated, from a search engine, with a specific symptom. They need to match their symptom, try the most likely fix first, and know when to stop and ask for help.

<source>
{{SOURCE}}
</source>

Step 1 – Analyze (do not output this step). From <source>, identify each distinct symptom the reader can observe: an error message, a behavior, or a missing result. For each symptom, list the possible causes and their resolutions. Estimate how often each cause appears in the source.

Step 2 – Write the article using these rules:
1. Organize by symptom, not by cause. Each symptom is a heading written the way the reader would describe it, such as "Webhooks are not delivered" or the exact error text in quotes.
2. Under each symptom, order causes from most to least likely, and from quickest to slowest to check when likelihood is similar.
3. For each cause, write:
   - **Cause:** one sentence.
   - **How to check:** a concrete check with an observable result.
   - **Resolution:** numbered steps.
4. Quote error messages exactly, in code formatting, so they match search queries.
5. Never tell the reader to do something that could lose data without a warning first.
6. If the source gives a cause but no resolution, write "Resolution: Contact support" and add [TBD: self-service fix?].
7. Do not include causes that the reader cannot check or fix themselves; mention them only in the escalation section as information to give support.

Output structure:

# Troubleshoot {{PROBLEM_AREA}}

{One sentence on what this article covers.}

## Quick checks
{Three to five checks that resolve most cases, as a bulleted list.}

## {Symptom 1}
### {Cause A}
...

## Still not working?
{{ESCALATION_PATH}}. List the information the reader should include when they contact support: IDs, timestamps, logs.
```

## Example

**Input (abridged):**

```text
Tickets last quarter re webhooks:
- 40% endpoint returned non-2xx, we retry 5x over 24h then disable
- 25% customer firewall blocks our IPs (list at /docs/ip-ranges)
- 20% signature verification fails on their side, usually using parsed body instead of raw body
- 15% endpoint slower than 10s timeout
Error in dashboard: "Endpoint disabled after repeated failures"
```

**Output (abridged):**

```markdown
# Troubleshoot webhook delivery

## Quick checks
- Your endpoint returns a `2xx` status code within 10 seconds.
- Your firewall allows traffic from our [published IP ranges](/docs/ip-ranges).
- You verify signatures against the raw request body, not a parsed object.

## "Endpoint disabled after repeated failures"
### Your endpoint returns an error status
**Cause:** Your endpoint returned a status other than `2xx` for every retry over 24 hours.
**How to check:** In the dashboard, open the endpoint and view **Recent deliveries**. Look for status codes outside the 200–299 range.
**Resolution:**
1. Fix the error in your endpoint code.
2. Select **Re-enable endpoint**. [TBD: confirm button label]
3. Select **Resend** on the failed events. [TBD: does resend exist?]

## Your server rejects webhook signatures
### Your code verifies a parsed body
...
```

## Why it works

- **A hidden analysis step** makes the model build the symptom–cause map before writing, which improves ordering without cluttering the output.
- **Symptom headings in the reader's words** match search queries and how people scan.
- **Rule 7** keeps the article actionable and moves internal-only causes to a useful place: the support handoff.

## Variations

- **Decision tree:** ask for a Mermaid flowchart of the checks in addition to the article.
- **Internal runbook:** set the audience to "on-call engineers" and remove rule 7.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Article organized by cause | Source was organized by cause | Rule 1; reject output whose headings are not observable |
| Generic fixes ("restart and try again") | Thin source | Ask support for ticket resolutions, not only descriptions |
| Error strings paraphrased | Model normalizes wording | Rule 4; compare against product strings |

## Quality checklist

- [ ] Error messages match the product exactly.
- [ ] Every "How to check" has an observable result.
- [ ] Support has reviewed the escalation information list.

## Changelog

| Version | Change |
|---------|--------|
| 1.0.0 | Initial version |
