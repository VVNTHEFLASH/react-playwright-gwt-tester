# Test discovery and design

Read the repository's AGENTS.md instructions and the relevant source/tests before inferring behavior. Map routes and major user journeys, then inspect components, form validation, state transitions, API contracts, loading/error/empty states, and existing coverage. Use browser exploration when available and safe; source inspection alone may not establish runtime behavior.

Prioritize by business criticality, user impact, failure likelihood, complexity, existing coverage, and execution cost. Common candidates include navigation, validation, authorization, CRUD, search/filter/sort/pagination, loading/error/empty states, dialogs, responsive behavior, API-driven UI, accessible keyboard interaction, and critical regressions. Select only scenarios in the requested scope.

For each proposed scenario record: feature, identifier, GWT preconditions/action/outcome, evidence for expected behavior, priority, test data/setup, and dependencies. Label requirements as confirmed or inferred. Clarify material ambiguity instead of turning a guess into an assertion.

Favor deterministic tests at user-visible boundaries. Avoid duplicating lower-level unit coverage in browser tests when an end-to-end assertion adds little confidence. Consider negative and boundary cases where they protect a meaningful user journey.
