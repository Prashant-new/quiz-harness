# quiz-harness

## Purpose
This harness helps OpenCode develop our student quiz application.
It provides project instructions and a custom question_bank checker.

## Current setup
- Coding agent: OpenCode
- Installed version: 1.19.0
- Mode: Big Pickle (as displayed in OpenCode)
- Provider shown: OpenCode
- Agent mode: Build
The homework specifies version 1.18.31 unless a newer version has been approved.
Our installed version currently differs.

## Harness files
- AGENTS.md: project context and development instructions.
- SPEC.md: describes the quiz application's required behaviour.
- tools/check_questions.py: validates the question bank.
- .opencode/tools/check_questions.ts: lets OpenCode call the checker.

## Installation
Python and OpenCode must be installed.

Copy the three harness files into the quiz application's root,
preserving their folder paths. The quiz project must contain questions.json.

Start OpenCode from the quiz application's root folder.

## Running the checker manually 
Run from the quiz application's root:
 python tools/check_questions.py
The checker returns JSON containing:
- passed: whether validation succeeded.
- checked_questions: how many questions were checked.
- errors: the validation problems found

## Using the tool in OpenCode
Ask OpenCode:

"Use the custom check_questions tool to validate questions.json
and report the result."

## Milestone 2 – Verification Loop

For Milestone 2, we extended our quiz harness with additional verification functionality.

### Custom Tools

- `check_questions`: Validates quiz question data and checks the stored answers against the reference answer key.
- `run_quiz_test`: Runs automated tests for the quiz application's behaviour.

### Verification Loop

OpenCode uses the verification tools to check its implementation. When a test fails, the agent can modify the code and execute the check again.

The verification loop is:

**Test → Failure → Code correction → Retest → Pass**

### Stop Criterion

Both verification tools share a maximum of three verification attempts per OpenCode session.

The fourth verification call is blocked.

We implemented automated tests in `.opencode/tests/check_verification_limit.mjs`. All four retry-limit tests passed.

### Permissions and Isolation

Permissions are configured in `opencode.jsonc`.

The configuration restricts file access, source-code modification, and command execution.

The permission concept and known limitations are documented in `SECURITY.md`.

### Verification Limit Test

From the target application's root directory, run:

```powershell
node --no-warnings .opencode\tests\check_verification_limit.mjs
```

The expected result is four passing tests.

## Limitations
The checker validates the structure of the question data.
It does not verify factual corrections, browser navigation, or application scoring.
