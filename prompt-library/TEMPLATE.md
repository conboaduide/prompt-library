---
name: <prompt-name>
version: 1
model: <model used for testing, e.g. gemini-2.x-flash>
owner: Vu Nguyen Van Anh
updated: YYYY-MM-DD
variables: [<variable_1>, <variable_2>]
---

# <Prompt name> – v<version>

## Purpose

What business problem this prompt solves, who uses it, and in which channel.

## Input variables

| Variable | Description | Example |
|---|---|---|
| `{{variable_1}}` | ... | ... |

## Prompt

```xml
<role>...</role>
<task>...</task>
<rules>...</rules>
<output_format>...</output_format>
```

## Example

**Input:**

> ...

**Expected output:**

> ...

## Evaluation

- Test set: [evals.csv](evals.csv) (<n> cases)
- Result: <x>/<n> passed – see [results](../../results/)
- Main failures: ...

## Changes from previous version

- What changed, and why (link to the failing test cases).
