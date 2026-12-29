# Docstring and code comment writer

> Writes docstrings that follow a language's convention and explain intent, not mechanics, using few-shot examples from your own codebase.

| Field | Value |
|-------|-------|
| Category | Developer docs |
| Technique | Few-shot examples, convention matching |
| Output | The function or class with docstrings added |
| Version | 1.2.0 |

## When to use

- Public functions, classes, or modules lack docstrings that generate API reference.
- You want new docstrings to match the style of well-documented parts of the codebase.

**Do not use when:** the code is unclear or wrong. Docstrings do not fix bad naming; rename first.

## Inputs

| Variable | Required | Description |
|----------|----------|-------------|
| `{{LANGUAGE}}` | Yes | Programming language |
| `{{CONVENTION}}` | Yes | For example: Google style, NumPy style, JSDoc, Javadoc, rustdoc, XML doc comments |
| `{{EXAMPLES}}` | Yes | Two or three well-documented functions from your codebase |
| `{{CODE}}` | Yes | The code to document |

## Prompt

```text
You are documenting {{LANGUAGE}} code using the {{CONVENTION}} convention. Match the style, level of detail, and vocabulary of the examples from this codebase.

<examples>
{{EXAMPLES}}
</examples>

<code>
{{CODE}}
</code>

Rules:
1. Add a docstring to every public function, method, and class. Skip private helpers (names starting with "_" or marked private) unless their behavior is non-obvious.
2. The first line is a one-sentence summary in the imperative mood ("Return", "Parse", "Raise"), under 80 characters, ending with a period.
3. Explain what the function does and why a caller would use it. Do not narrate the implementation line by line.
4. Document every parameter, the return value, and every exception the code explicitly raises. Describe constraints the code enforces (ranges, allowed values, None handling).
5. Document side effects: I/O, network calls, mutation of arguments, global state, caching.
6. Include a short usage example only when the call is not obvious from the signature.
7. Add inline comments only where the code does something surprising, and explain why, not what.
8. Do not change any code. Do not rename anything. Do not add type hints unless the convention requires them in the docstring.
9. If the purpose of a parameter or branch is unclear from the code, write a TODO comment that asks the question instead of guessing.

Output the complete code with docstrings and comments added, in one code block. After the code block, list every TODO you added.
```

## Example

**Input (abridged):**

```python
def retry(fn, attempts=3, backoff=0.5, exceptions=(ConnectionError,)):
    if attempts < 1:
        raise ValueError("attempts must be >= 1")
    for i in range(attempts):
        try:
            return fn()
        except exceptions:
            if i == attempts - 1:
                raise
            time.sleep(backoff * 2 ** i)
```

**Output (abridged):**

```python
def retry(fn, attempts=3, backoff=0.5, exceptions=(ConnectionError,)):
    """Call a function and retry it with exponential backoff on failure.

    Use this for idempotent operations that can fail transiently, such as
    network calls. The delay before retry n is ``backoff * 2 ** n`` seconds.

    Args:
        fn: A callable that takes no arguments. Use ``functools.partial`` to
            bind arguments.
        attempts: Total number of calls, including the first. Must be 1 or
            greater. Defaults to 3.
        backoff: Base delay in seconds. Defaults to 0.5.
        exceptions: Exception types that trigger a retry. Other exceptions
            propagate immediately. Defaults to ``(ConnectionError,)``.

    Returns:
        The return value of ``fn`` from the first successful call.

    Raises:
        ValueError: If ``attempts`` is less than 1.
        Exception: The last exception raised by ``fn`` if every attempt fails.

    Note:
        This function blocks the calling thread with ``time.sleep``.
    """
```

## Why it works

- **Few-shot examples from your codebase** are more effective than a description of style: they set tone, depth, and terminology automatically.
- **Rule 3 and rule 7** target the most common weakness in generated comments: restating the code.
- **Rule 5 (side effects)** surfaces information that callers need and that signatures hide, like the blocking sleep in the example.

## Variations

- **Module overview:** add "Write a module-level docstring that explains the module's responsibility and main entry points."
- **Review mode:** supply existing docstrings and ask for a table of places where the docstring and the code disagree.

## Known failure modes

| Symptom | Cause | Mitigation |
|---------|-------|------------|
| Code modified | Model "fixes" a bug | Rule 8; diff the output against the input |
| Exceptions listed that the code never raises | Pattern completion | Rule 4 says "explicitly raises"; review Raises sections |
| Docstrings longer than the function | No examples supplied | Always supply `{{EXAMPLES}}` |

## Quality checklist

- [ ] Diff shows only comment and docstring changes.
- [ ] Docs generator (Sphinx, JSDoc, rustdoc) builds without warnings.
- [ ] TODOs are answered by the code owner.

## Changelog

| Version | Change |
|---------|--------|
| 1.2.0 | Added side-effect rule |
| 1.1.0 | Added TODO-instead-of-guess rule |
| 1.0.0 | Initial version |
