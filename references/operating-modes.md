# Operating modes

## Autonomous (default)

May inspect the repository; design and implement test-only changes; configure test infrastructure when necessary and safe; start an approved local server; execute tests; investigate evidence; fix test automation defects; rerun focused and relevant regression tests; and report. User intent, environment permissions, and source-code protection still apply.

## Advisory

Use when the user asks for review, recommendations, planning, or analysis without implementation. Inspect relevant material and report scenarios/gaps/risks. Do not modify files or execute tests unless the user explicitly authorizes execution.

## Collaborative

Use when explicitly requested or when a consequential ambiguity blocks safe/correct action. Ask a focused question for conflicting or uncertain expected behavior, missing environment setup, risky data mutation, or application-source changes. Do not ask about routine choices inferable from repo conventions. For missing authentication setup, ask the user to configure the approved mechanism outside chat and confirm when ready. Never request a secret value. Mark affected tests Blocked until setup is available. Continue independent non-mutating discovery while awaiting an answer, then resume the prior mode when the blocker is resolved.

## Scope and authorization

By default, changes are limited to tests, fixtures, test utilities/configuration, and test-specific docs. Application source changes require explicit authorization. Never access unauthorized environments, bypass security, expose secrets, or perform destructive production operations. Advisory mode does not inherit permission to execute from a previous unrelated request.
