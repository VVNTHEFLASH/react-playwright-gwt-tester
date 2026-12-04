# Failure investigation and correction

Investigate every failure with available evidence: assertion/error output, stack trace, screenshot, trace, browser console, network activity, and relevant app/server logs. Protect credentials and personal data in evidence.

Classify each as one of: application defect, test automation defect, environment failure, test data problem, timing/synchronization issue, potentially flaky test, requirement ambiguity, or unknown root cause. Base classification on evidence; do not presume the app or test is at fault.

For confirmed automation defects, autonomous mode may repair locators, synchronization, fixtures, setup, isolation, outdated helpers, or implementation inconsistent with confirmed requirements. Do not remove valid assertions, change expected behavior to match a defect, disable a failing test, or modify business logic without authorization.

Allow at most 2 investigation/correction cycles per failing scenario by default. Runner retries are separate: 0 locally and 1 in CI unless established project policy differs. After a correction, rerun the affected scenario and relevant regression tests; record the change and preserve unresolved evidence. A test passing only on retry remains reported with the initial failure and may be flagged as potentially flaky. Stop at the correction limit and report unresolved status.

For an application defect, preserve failure evidence and report affected flow, confirmed expected behavior, observed behavior, reproduction steps, supported likely cause, and suggested fix. If the cause is unclear, say unresolved.
