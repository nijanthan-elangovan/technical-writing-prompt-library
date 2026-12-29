# SME interview planner

> Prepares a focused interview plan for a subject-matter expert, with prioritized questions, follow-up branches, and a capture template, so that one meeting produces enough material to write from.

| Field | Value |
|-------|-------|
| Category | Knowledge capture |
| Technique | Question design, branching follow-ups, time-boxing |
| Output | Interview guide and a notes template |
| Version | 1.0.0 |

## When to use

- You have limited time with an engineer, product manager, or specialist.
- You are documenting a feature you have not used yet.

**Do not use when:** the answers already exist in a spec or ticket. Read first; ask only about what is missing.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{TOPIC}}` | Yes | Feature or process to document |
| `{{DELIVERABLES}}` | Yes | What you will write, for example "a concept page and two task topics" |
| `{{KNOWN_INFO}}` | Yes | What you already know from specs, tickets, or demos |
| `{{SME_ROLE}}` | Yes | The expert's role |
| `{{DURATION}}` | Yes | Meeting length in minutes |

## Prompt

```text
You are a senior technical writer preparing to interview a {{SME_ROLE}} about {{TOPIC}}. You will use the interview to write {{DELIVERABLES}}. The meeting lasts {{DURATION}} minutes, and you may not get a second one.

What you already know:
<known_info>
{{KNOWN_INFO}}
</known_info>

Create an interview plan.

Rules for questions:
1. Do not ask anything already answered in <known_info>. Instead, list those facts under "Confirm quickly" so the SME can correct them in one pass.
2. Ask open questions that start with what, how, when, or why. Avoid yes/no questions except for confirmation.
3. Prioritize questions that only this SME can answer: intent, edge cases, limits, failure modes, and "what do users get wrong".
4. For each main question, add one or two follow-up questions for likely answers ("If they mention X, ask...").
5. Include at least one question that asks the SME to demonstrate rather than describe.
6. Include a question about who else to talk to and where the source of truth lives.

Output:

### Goal
One sentence: what you must leave the meeting with.

### Confirm quickly (first 5 minutes)
Bulleted facts from <known_info> to confirm or correct.

### Questions
Group under headings matching each deliverable. For each question:
| Priority (Must / Should / Could) | Question | Follow-ups | Why it matters for the doc |

Allocate time so that all Must questions fit in the first 70% of the meeting.

### Closing (last 5 minutes)
Questions about reviewers, source of truth, and follow-up.

### Notes template
A Markdown template with headings for each deliverable, where you can capture answers, quotes, and open items during the meeting.

### Pre-meeting message
A short message (under 100 words) to send the SME in advance: the goal, two or three main topics, and anything to prepare, such as a test account or demo environment.
```

## Example

**Input (abridged):**

```text
Topic: Data retention policies feature
Deliverables: concept page "How data retention works", task "Configure a retention policy"
Known: Admins set retention per workspace; options 30, 90, 365 days, or forever. Deleted data goes to trash first.
SME role: Backend engineering lead
Duration: 30
```

**Output (abridged):**

```markdown
### Goal
Leave with the full lifecycle of a deleted item, all limits, and the configuration steps verified by demo.

### Confirm quickly
- Retention is set per workspace, not per project.
- Options are 30, 90, 365 days, or forever.
- Deleted items go to the trash before permanent deletion.

### Questions – Concept: How data retention works
| Priority | Question | Follow-ups | Why it matters |
|----------|----------|------------|----------------|
| Must | What happens to an item, step by step, from the moment its retention period ends? | If trash is mentioned: how long does it stay in trash, and can admins restore it? | Core lifecycle for the concept page |
| Must | What happens to existing data when an admin shortens the retention period? | Is there a warning or grace period? | Highest risk of data loss |
| Should | What do users most often misunderstand about retention? | Have support tickets shown this? | Feeds a "common misconceptions" section |

### Pre-meeting message
Hi, thanks for making time on Thursday. I'm writing the docs for data retention and want to make sure I describe the lifecycle and limits correctly. I'd like to cover (1) what happens to data when retention ends, (2) what changes when a policy is edited, and (3) a quick demo of setting a policy. If you can have a test workspace ready, that would help a lot.
```

## Why it works

- **"Confirm quickly"** respects the SME's time and catches wrong assumptions early.
- **Priorities and time allocation** make sure the critical questions are asked even if the meeting runs short.
- **"Why it matters for the doc"** keeps every question tied to a deliverable, which prevents interesting but useless tangents.

## Variations

- **Async interview:** convert the plan into a written questionnaire with the Must questions only.
- **Group interview:** add a column for which SME should answer each question.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Generic questions ("Can you tell me about the feature?") | Thin known info | Supply specs and demo notes in `{{KNOWN_INFO}}` |
| Too many Must questions | No prioritization pressure | Limit to five Must questions for 30 minutes |

## Quality checklist

- [ ] Pre-meeting message sent at least a day before.
- [ ] Notes template open during the meeting.
- [ ] Open items assigned an owner before the meeting ends.

## Changelog

| Version | Change |
|---------|--------|
| 1.0.0 | Initial version |
