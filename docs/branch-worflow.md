Git Branch Workflow

Branch Structure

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
    B --> I[Release Pull Request]
    I --> A


Workflow Explanation

1. The `main` branch contains stable release versions.
2. The `develop` branch is used to integrate completed features.
3. Feature branches are created from `develop` for individual tasks.
4. Developers commit and push their changes to feature branches.
5. A Pull Request is created to merge feature changes into `develop`.
6. After review and validation, approved changes are merged into `develop`.
7. A separate release Pull Request is created from `develop` to `main`.
8. Only approved and validated changes should enter `main`.

Current Implementation

- Main branch: `main`
- Integration branch: `develop`
- Feature branch: `feature/add-readme`
- Completed: README Pull Request #1 merged into `develop`.