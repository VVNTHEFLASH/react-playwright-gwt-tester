# Playwright implementation and execution

## Repository adaptation

Inspect `package.json`, lockfiles, scripts, framework config, routes, test config, fixtures, CI workflows, and environment examples. Match npm/pnpm/yarn/bun and existing naming/layout. Reuse installed Playwright and conventions; do not replace working infrastructure without reason. For Next.js, Vite, or other React frameworks, use the repository's actual dev/build command and routing model. Do not infer proxy, base URL, auth, or environment configuration.

If Playwright Test is absent, determine whether adding it is necessary and safe. Follow package-manager conventions and applicable approval restrictions; avoid installs that modify shared or production environments. State blockers when setup cannot be completed safely.

## Test quality

- Prefer `getByRole`, `getByLabel`, and other user-facing locators. Use test IDs only when semantic selectors are unsuitable and the app already exposes a stable test hook.
- Use web-first assertions (`toBeVisible`, `toHaveText`, etc.) and locator/action auto-waiting. Avoid arbitrary sleeps and implementation-coupled selectors.
- Isolate tests; avoid shared mutable state and order dependence. Use deterministic fixtures/data and safe cleanup when supported.
- Use approved environment variables or fixtures to supply credentials at runtime. Refer to configuration names in setup requests and keep their values out of the conversation. Capture only evidence that can be stored without exposing secrets.
- Prefer the existing `webServer`, baseURL, project, reporter, and fixture configuration. Do not overwrite config wholesale.

## Execution

Use Chromium by default; run Firefox or WebKit when requested or when the project requires them. Confirm target is local/test/staging and safe before actions that write data. Never target production destructively. Run the narrowest relevant test first, then relevant regression coverage after corrections. Capture runner output and available traces/screenshots/logs when useful, storing artifacts in project-appropriate ignored locations. If setup or environment prevents execution, mark it Blocked or Not executed and explain why; never report an unrun test as passed.
