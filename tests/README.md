# Tests

## Purpose

This folder contains the files that check whether the project works correctly.

## What to Place Here

| Type | What it checks | Suggested location |
|---|---|---|
| Unit tests | One function, class, or component by itself | `tests/unit/` |
| Integration tests | Several parts working together | `tests/integration/` |
| System or end-to-end tests | A complete user task | `tests/system/` |
| Manual test records | Steps carried out by a person, such as hardware or usability tests | `tests/manual/` |
| Test data | Small, non-sensitive sample inputs | `tests/data/` |

Create only the folders you need. If your framework expects tests beside the source code, follow the framework and state the location here.

## Naming Conventions

- Follow the pattern your test tool expects, because many tools find tests by file name.
- Name each test file after the part it checks, for example `test_invoice_calculator`.
- Use the same test case IDs, such as `TC-01`, here and in the main README.

## Examples of Acceptable Content

- An automated test confirming that an invalid login is rejected
- An integration test confirming that a submitted form is saved in the database
- A script that evaluates a trained model on a held-out test set
- A manual record comparing sensor readings with a reference instrument

Do not use real personal data as test data.

## Running the Tests

```bash
[TEST_COMMAND]
```

If there are no automated tests, explain how the project was tested manually.

## Manual Test Record Format

```markdown
### TC-01: [TEST_CASE_NAME]

- Date and tester: [YYYY-MM-DD], [TESTER_NAME]
- Setup: [CONDITIONS_BEFORE_THE_TEST]
- Steps: [ACTIONS_PERFORMED]
- Expected result: [EXPECTED_RESULT]
- Actual result: [ACTUAL_RESULT]
- Status: [PASS_OR_FAIL]
```

Summarize the important results in the Testing and Results section of the [main README](../README.md#testing-and-results).
