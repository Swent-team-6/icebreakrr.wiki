# Protocols

**# TODO: To complete**

This section defines the workflows that maintain code quality and productivity.

## Code Review Process
- All pull requests must be reviewed by at least one other team member.
- Code should be tested locally before submission.
- Pull requests should include a clear description of the changes.

## Communication Protocol for Complex Merges
- Use Slack or the team's communication tool to discuss potential merge conflicts before pushing.
- Create small, incremental pull requests to avoid large merge conflicts.

## Branch Naming Conventions
- `feature/feature-name`
- `bugfix/issue-number`
- `hotfix/issue-description`

## Testing Protocol
- All new features must include unit tests using JUnit.
- Use MockK for mocking dependencies during tests.
- Test coverage should not decrease after a pull request is merged.
