# Docs-as-tests validator

> Converts a procedure or tutorial into an executable test plan, so that each step can be verified by a person or an automated test, and flags steps that cannot be tested.

| Field | Value |
|-------|-------|
| Category | Review and QA |
| Technique | Step decomposition, testability rubric, adversarial "fresh user" simulation |
| Output | Test plan table, environment checklist, and testability score |
| Version | 1.0.0 |

## When to use

- Before publishing a tutorial or quick start.
- To set up regular regression checks on high-traffic procedures.
- To hand a procedure to QA or to an automation framework.

**Do not use when:** the content is conceptual. Only procedures and tutorials have steps to test.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{PROCEDURE}}` | Yes | The procedure or tutorial text, including code |
| `{{ENVIRONMENT}}` | No | Known test environment details: OS, versions, accounts |
| `{{AUTOMATION_TARGET}}` | No | For example "shell script", "Playwright", or "manual only" |

## Prompt

```text
You are a QA engineer who tests documentation. Imagine you are a new user with a clean machine and only the permissions the procedure states. Follow the procedure literally; do not use knowledge the procedure does not give you.

<procedure>
{{PROCEDURE}}
</procedure>

Known environment: {{ENVIRONMENT}}
Automation target: {{AUTOMATION_TARGET}}

Step 1 – Environment. List everything a clean environment must have before step 1 works, including anything the procedure assumes but does not state (tools, versions, accounts, network access, environment variables). Mark each item STATED or ASSUMED.

Step 2 – Test plan. For each step in the procedure, write a test case:
| Step | Action | Expected result | How to verify | Testability | Issue |
- Expected result: what the reader should observe. If the procedure does not say, write "Not stated".
- How to verify: a command, UI check, or assertion that proves the step worked.
- Testability: AUTO (can be scripted), MANUAL (needs a human), or BLOCKED (cannot be tested as written).
- Issue: anything that would stop a literal reader: missing values, undefined placeholders, commands that depend on an earlier unstated step, platform-specific commands without alternatives.

Step 3 – Score. Testability score = (AUTO + MANUAL) ÷ total steps, as a percentage. List each BLOCKED step and the change that would unblock it.

Step 4 – Automation sketch. If the automation target is not "manual only", write a skeleton test for the AUTO steps in that format. Use placeholders for secrets; never put real credentials in the output.
```

## Example

**Input (abridged):**

```text
1. Install the CLI: brew install acme
2. Log in: acme login
3. Deploy: acme deploy --project my-app
You should see your app live.
```

**Output (abridged):**

```markdown
### Step 1 – Environment
| Requirement | Status |
|-------------|--------|
| macOS or Linux with Homebrew | ASSUMED (no Windows alternative given) |
| Acme account | ASSUMED |
| Existing project named `my-app` | ASSUMED (never created in the procedure) |

### Step 2 – Test plan
| Step | Action | Expected result | How to verify | Testability | Issue |
|------|--------|-----------------|---------------|-------------|-------|
| 1 | `brew install acme` | Not stated | `acme --version` exits 0 | AUTO | No Windows install path |
| 2 | `acme login` | Not stated | `acme whoami` returns the account | MANUAL | Opens a browser; headless method not documented |
| 3 | `acme deploy --project my-app` | "App live" | HTTP 200 from deployed URL | BLOCKED | Project `my-app` is never created; deployed URL not given |

### Step 3 – Score
Testability: 2 of 3 steps (67%).
- Step 3: add a step that creates the project (or explain how to find an existing project name), and show where the deployed URL appears.
```

## Why it works

- **The "literal new user" role** exposes hidden assumptions that experienced writers and SMEs no longer notice.
- **STATED versus ASSUMED** turns vague "missing prerequisites" feedback into a precise list.
- **A testability score** is a simple metric to track across a doc set and over time.

## Variations

- **Doc Detective or similar tools:** set the automation target to your docs-testing framework's JSON format.
- **Cross-platform check:** ask for a separate Issue column for each OS.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Model "fills in" missing steps and marks them AUTO | Helpfulness | Role says follow literally; check that Issue column is not empty for gaps |
| Automation sketch uses invented CLI flags | Pattern completion | Restrict sketch to commands present in the procedure |

## Quality checklist

- [ ] The procedure was run in a clean environment, not only analyzed.
- [ ] All ASSUMED prerequisites are added to the procedure or confirmed as reasonable.
- [ ] BLOCKED steps fixed before publishing.

## Changelog

| Version | Change |
|---------|--------|
| 1.0.0 | Initial version |
