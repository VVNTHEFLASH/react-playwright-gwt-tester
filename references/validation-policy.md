# Validation policy

Validate as applicable: test syntax/type compatibility; Playwright config; test discovery; runtime execution; meaningful assertion outcomes; isolation/order independence; retry behavior; skip rationale; and report accuracy. A build/type check is not a substitute for execution, and execution of selected scenarios is not proof of complete coverage.

Use distinct statuses:

- **Passed:** runner completed the scenario successfully and its meaningful assertions ran.
- **Failed:** an assertion or runtime behavior failed.
- **Skipped:** intentionally skipped with explicit rationale and evidence.
- **Blocked:** execution cannot proceed due to a prerequisite such as unavailable authorized environment, credentials, data, or external dependency.
- **Not executed:** scenario was in scope but was not run; explain the reason.

Preserve initial failed outcomes even when reruns pass. Report partial verification honestly, including commands and scope actually executed. Never suppress failures or claim validation that was not performed.

A skipped case must include identifier, name, reason, supporting evidence, dependency/limitation, and next action. Do not turn temporary infrastructure/data absence into a green skip; classify it Blocked or Not executed.
