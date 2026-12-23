Git Branch Workflow

1. Branch Structure

```mermaid
flowchart TD
    A[main - Stable Release]
    B[develop - Integration Branch]
    C[feature/add-readme]
    D[Other Feature Branches]

    A --> B
    B --> C
    B --> D
    C --> E[Commit Changes]
    E --> F[Push Feature Branch]
    F --> G[Create Pull Request]
    G --> H[Review and Merge into develop]
    H --> B
    B --> I[Create Release Pull Request]
    I --> J[Review and Approval]
    J --> K[Merge into main]
```

2. Workflow Explanation

1. The `main` branch contains stable release versions.
2. The `develop` branch is used to integrate completed features.
3. Feature branches are created from `develop`.
4. Developers make changes and commit them to feature branches.
5. Feature branches are pushed to GitHub.
6. A Pull Request is created from the feature branch to `develop`.
7. Changes are reviewed and merged into `develop`.
8. A release Pull Request is created from `develop` to `main`.
9. Required reviews and branch protection checks are completed before merging into `main`.

3. Branch Protection

- `main` is protected using a GitHub repository ruleset.
- `develop` is protected using a GitHub repository ruleset.
- Changes follow the Pull Request workflow.

4. Tools Used

- Git
- GitHub
- Command Prompt
- Visual Studio Code

5. Purpose

This workflow provides organized development, controlled integration, code review and a protected release process.