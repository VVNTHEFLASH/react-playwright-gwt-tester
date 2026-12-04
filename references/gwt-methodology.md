# Given–When–Then methodology

A scenario describes an observable behavior, not an implementation detail.

- **Given:** starting page/state, relevant data, role/auth state, and preconditions.
- **When:** user action or event that triggers behavior.
- **Then:** visible or otherwise user-observable outcome, asserted explicitly.

Keep each scenario focused on one behavior. Include meaningful assertions; action-only scripts are incomplete. Use confirmed requirements for expected outcomes. Mark inferred behavior in planning/report notes and ask when the uncertainty changes what should pass.

## Native Playwright Test form

Use `test.describe` for a feature and a descriptive test name that preserves the GWT story. Comments or `test.step` can make Given/When/Then visible where helpful; do not add a Gherkin runner solely for formatting.

```ts
test('Given an invalid email, when the form is submitted, then validation is shown', async ({ page }) => {
  // Given: the user is on the registration page.
  await page.goto('/register');

  // When: they submit an invalid email.
  await page.getByLabel('Email').fill('invalid');
  await page.getByRole('button', { name: 'Create account' }).click();

  // Then: a useful validation message is visible.
  await expect(page.getByText('Enter a valid email address')).toBeVisible();
});
```

Adapt copy, routes, and controls to the application; the snippet is illustrative, not a requirement.
