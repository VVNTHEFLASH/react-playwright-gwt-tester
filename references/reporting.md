# Test reporting

Persist a concise Markdown report in a project-appropriate location, following local conventions. Prefer unique/timestamped execution records. Do not commit generated reports or sensitive artifacts unless requested. Use Playwright's JSON and HTML reporters when available/configured; keep machine-readable output for the run and summarize its location. Avoid placing secrets or sensitive user data into reports, screenshots, or traces.

Include:

- Execution summary: project, timestamp/timezone when known, target environment, browser, mode, scope, total scenarios, and counts for Passed, Failed, Skipped, Blocked, Not executed.
- Per scenario: identifier, feature, scenario, GWT summary, status, assertion outcome, and failure classification when relevant.
- Failure analysis: expected vs observed, error details, classification/root cause or unresolved state, evidence location, corrective action, and final verification outcome.
- Skipped/blocked cases: rationale, evidence, dependency, and next action.
- Test modifications, material coverage gaps, and a calibrated final assessment.

Use actual runner evidence for counts. Preserve first-run failures when reporting later successful retries. Do not imply full coverage from a selected test run.
