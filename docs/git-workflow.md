# Git Workflow

## Recommended Workflow
EduOS Beta should use a structured Git workflow that supports safe collaboration and long-term maintainability.

## Branch Strategy
- main: contains production-ready code only.
- develop: holds the integration branch for ongoing work.
- feature branches: used for new features and significant enhancements.
- bugfix branches: used for fixing non-critical issues that are not urgent enough for hotfixes.
- release branches: used to prepare a release candidate and stabilize the code before merging to main.
- hotfix branches: used for urgent production fixes that require immediate attention.

## Branching Guidelines
- Create short-lived branches with clear names.
- Keep feature branches focused on one concern.
- Merge back into develop or main through pull requests.
- Avoid direct commits to main unless the change is an emergency hotfix.

## Commit Message Convention
Use a clear and consistent convention such as:
- feat: add a new capability
- fix: resolve a bug or issue
- docs: update documentation
- refactor: improve structure without changing behavior
- test: add or improve tests
- chore: maintenance and tooling updates

## Pull Request Expectations
- keep changes reviewable
- include context and intent
- ensure the change aligns with the project standards
- avoid merging without review when possible
