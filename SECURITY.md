# Security and Permissions – Milestone 2

## 1. Permission Concept

We use OpenCode 1.18.31. Permissions are configured in `opencode.jsonc` using a deny-by-default approach.

- **ALLOW:** Read quiz source files, modify approved application files, and execute our custom verification tools (`check_questions` and `run_quiz_test`).
- **ASK:** Some deletion commands (`rm`, `del`, `erase`, `rd`, `rmdir`) are configured to require confirmation.
- **DENY:** Access to secret files, unauthorized shell commands, modification of harness files, and destructive commands such as `Remove-Item`, `git clean`, `git rm`, and `git push`.

## 2. Sandbox and Isolation

OpenCode runs in the quiz project directory. File access and modification are restricted through the configured permission rules.

We do not currently use an operating-system-level sandbox such as a container or Windows Sandbox. Therefore, these restrictions do not provide complete isolation.

## 3. Stop Criterion

Our verification tools share a maximum of **three verification attempts per OpenCode session**. The fourth call is blocked.

We tested this using `check_verification_limit.mjs`. All four automated tests passed.

## 4. Testing and Limitations

- ALLOW and DENY permission tests passed.
- ASK commands sometimes executed without visible confirmation.
- The verification limit can be bypassed through execution paths outside the protected tools.
- Our permission configuration is not a complete security boundary.

These limitations are documented for future improvement.
