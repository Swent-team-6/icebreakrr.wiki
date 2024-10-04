# Protocols

This section defines the workflows that maintain code quality and productivity.

# Pull Request Guidelines

All pull requests must be reviewed by at least **two other team members**.  
Code should be tested locally before submission.  
Pull requests should include a clear description of the changes, including the purpose of the modifications and any relevant context.

### Additional Rules:
- The developer submitting the PR can **choose one of the two reviewers** if the selected reviewer has specific knowledge or involvement related to the code being reviewed.
- Reviewers should rotate with every PR to ensure that each developer has their PR reviewed by **different people than their previous PR**.
- If a reviewer was selected for the last PR, they should not be assigned again to the same developer until all other team members have reviewed a PR for that developer.
- The **Scrum Master (SM)** ensures that developers review the PRs they are assigned to **in a timely fashion** to avoid blocking the team’s progress.

---

# Pull Request Review Guidelines

- Read the entire code and comment on sections that could be improved, or where issues may arise. Ask questions when something isn’t clear or seems off.
- When reviewing a new feature, ensure **design patterns are properly applied** and look for potential integration issues.
- When reviewing changes to existing code, the code and commit messages together should clearly explain the changes, making them understandable even months later.
- Leave **positive feedback** when appropriate (e.g., praise for refactoring code or improving performance).
- Prefix your comments with a descriptor such as "Important", "Question", or "Nitpick" to give context to the nature of your feedback. This helps the author quickly prioritize which comments require action and which are simply suggestions or inquiries.
- Keep the focus on **constructive criticism**. Avoid making comments about the person who wrote the code, and instead frame suggestions around improvements to the code itself (e.g., "Have you considered…?" or "A possible improvement could be…").

If there is nothing major to discuss, it's acceptable to comment with **"LGTM"** (Looks Good To Me) for small changes or bug fixes. However, for larger PRs, always look for opportunities to discuss or clarify elements of the code.

All code reviews should be conducted in **English**, to maintain consistency and facilitate collaboration within the team.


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
