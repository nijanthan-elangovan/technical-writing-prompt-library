# Task-based procedure writer

> Turns notes, a recorded walkthrough transcript, or an SME's explanation into a numbered, task-based procedure that follows the DITA task model.

| Field | Value |
|-------|-------|
| Category | Documentation |
| Technique | Constraint lists, topic-type model, gap flagging |
| Output | Markdown task topic |
| Version | 1.3.0 |

## When to use

- You need step-by-step instructions for one user goal.
- Source material is unstructured: a call transcript, Slack thread, or engineer's notes.

**Do not use when:** the content explains a concept or lists reference data. Procedures do one thing: help the reader complete a task.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{TASK_GOAL}}` | Yes | What the reader wants to accomplish, as a verb phrase: "configure single sign-on" |
| `{{AUDIENCE}}` | Yes | Role and skill level |
| `{{SOURCE}}` | Yes | Notes, transcript, or draft |
| `{{UI_CONVENTIONS}}` | No | Your house conventions for UI elements. Default: bold for labels |

## Prompt

```text
You are a technical writer creating a task topic. The reader is {{AUDIENCE}}. They are in the middle of their work, with the product open, and want to finish this task with as little reading as possible.

Goal: {{TASK_GOAL}}

<source>
{{SOURCE}}
</source>

UI conventions: {{UI_CONVENTIONS}}

Rules for steps:
1. Each step contains exactly one action. If the source combines actions, split them.
2. Begin each step with an imperative verb: "Select", "Enter", "Run". Never begin with "Please" or "You should".
3. If a step has a location, put the location before the action: "In the Settings panel, select Security."
4. Put the result of a step, when it helps the reader confirm success, on a separate indented line starting with "Result:".
5. Put conditional steps in the form "If <condition>, <action>." Put the condition first.
6. Write UI labels exactly as they appear in the source. Format them according to the UI conventions.
7. Put commands, file paths, and values the reader types in code formatting.
8. Use no more than 10 top-level steps. If the task needs more, split it into sub-tasks with their own headings.
9. Put warnings before the step they apply to, not after.

Rules for content:
10. Use only facts in <source>. If a step is implied but its details are missing, write the step and add [TBD: <missing detail>].
11. Remove explanations of why the product works the way it does, unless the reader needs that explanation to make a decision in a step.

Output exactly this structure:

# {Title: gerund form of the goal, for example "Configuring single sign-on"}

{One or two sentences: what the reader achieves and why they would do it.}

## Before you begin
{Bulleted prerequisites: permissions, software versions, information the reader must have at hand. Write "None" if there are none.}

## Steps
{Numbered steps.}

## Verify
{How the reader confirms the task succeeded.}

## Next steps
{One to three links or follow-on tasks, if the source mentions any. Otherwise omit this section.}

## Writer notes
{Every [TBD] item and every place you split or reordered the source, so a reviewer can confirm the sequence is correct.}
```

## Example

**Input (abridged):**

```text
ok so for SSO they go to admin console > security, need to be org owner btw. hit "Add identity provider", pick SAML or OIDC. for SAML paste the metadata URL from okta/azure whatever, then save and test. test opens a popup and logs you in. if it works toggle "Enforce SSO" but warn them that locks out anyone without an IdP account incl. break-glass accounts unless they add them to bypass list first
```

**Output (abridged):**

```markdown
# Configuring single sign-on

Connect your identity provider so that members of your organization sign in with their company credentials.

## Before you begin
- You must be an organization owner.
- Have the SAML metadata URL from your identity provider, such as Okta or Microsoft Entra ID.

## Steps
1. In the admin console, select **Security**.
2. Select **Add identity provider**.
3. Select **SAML**.
4. In the **Metadata URL** field, paste the metadata URL from your identity provider. [TBD: confirm field label]
5. Select **Save**.
6. Select **Test connection**.
   Result: A sign-in window opens and signs you in through your identity provider.
7. Add your emergency (break-glass) accounts to the bypass list. [TBD: location of the bypass list]

   > **Warning:** The next step blocks sign-in for every user who does not have an account in your identity provider, including emergency accounts that are not on the bypass list.

8. Turn on **Enforce SSO**.

## Verify
Sign out, then sign in again. You are redirected to your identity provider.

## Writer notes
- Source mentioned OIDC but gave no steps; documented SAML only. [TBD: OIDC procedure]
- Moved the bypass-list instruction before "Enforce SSO" so the warning precedes the risky step.
- Field label in step 4 and bypass list location not in source.
```

## Why it works

- **Reader situation in the role** ("product open, middle of their work") justifies terse, action-only steps.
- **Rule 9 plus Writer notes** catches the most dangerous transcript habit: SMEs mention warnings after the step they apply to.
- **The gerund title and fixed sections** match the DITA task model, so output drops into structured authoring tools with little change.

## Variations

- **Minimalist mode:** remove "Verify" and "Next steps" for quick-reference cards.
- **CLI procedures:** add rule: "Show expected output after each command in a code block labeled `output`."
- **Multiple paths:** for SAML and OIDC, ask for a tabbed layout using your docs platform's tab syntax.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Steps describe UI the source never mentioned | Model fills in from similar products | Rule 10; check every UI label against the product |
| Two actions per step ("Select Save and close the window") | Source phrasing | Rule 1; re-run with "Check each step for the word 'and'." |
| Warning ends up after the step | Source order preserved | Rule 9; check the Writer notes for reordering |

## Quality checklist

- [ ] A colleague completed the task using only the procedure.
- [ ] Every UI label matches the current product build.
- [ ] Warnings appear before their steps.
- [ ] All `[TBD]` items are resolved.

## Changelog

| Version | Change |
|---------|--------|
| 1.3.0 | Added Writer notes for reordering transparency |
| 1.2.0 | Added the 10-step limit |
| 1.0.0 | Initial version |
