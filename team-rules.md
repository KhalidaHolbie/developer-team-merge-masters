# Team Rules & Collaboration Guidelines

## 1. General Rules

- Every team member must actively participate in the project.
- Communicate regularly and inform the team about your progress.
- Respect everyone's ideas and provide constructive feedback.
- Complete assigned tasks within the agreed deadlines.
- Keep the repository organized and up to date.

## 2. Branching Strategy

We use a feature-branch workflow to organize our development process.

- `main` — The stable branch containing the finalized project.
- `develop` — The integration branch where approved contributions are merged.
- `feature/name-surname` — Each team member's personal branch for their assigned tasks.

**Rules:**

- Never work directly on `main` or `develop`.
- Each team member must create and work on their own feature branch.
- Before starting new work, synchronize your branch with the latest `develop`.

## 3. Commit Guidelines

- Each team member must make at least **2 meaningful commits**.
- Commit messages must clearly describe the changes.
- Avoid vague messages such as `update`, `fix`, or `changes`.
- Make small, focused commits whenever possible.

Examples:

```bash
git commit -m "Add team member information"
git commit -m "Update project documentation"
```

## 4. Pull Request Workflow

All individual contributions must be submitted through Pull Requests.

1. Complete your assigned work on your personal feature branch.
2. Push your branch to GitHub.
3. Open a Pull Request targeting `develop`.
4. Another team member reviews your Pull Request.
5. The reviewer provides feedback or approves the changes.
6. The Team Lead reviews and merges the approved Pull Request into `develop`.

At the end of the project, the Team Lead creates a Pull Request from `develop` to `main` to merge the finalized work.

## 5. Code Review Rules

- Every team member must review at least one other member's Pull Request.
- Review changes carefully before approving.
- Provide clear and constructive suggestions.
- Do not approve your own Pull Request.
- Request changes if something needs improvement.

## 6. Merge Conflict Rules

- Always communicate with the team when a merge conflict occurs.
- Do not overwrite another member's work without discussion.
- Resolve conflicts carefully and verify the final changes.
- Ask for help when necessary.

## 7. Team Lead Responsibilities

The Team Lead is responsible for:

- Creating and maintaining the repository.
- Managing team collaboration and repository structure.
- Reviewing and merging approved Pull Requests into `develop`.
- Monitoring the team's progress.
- Merging the finalized `develop` branch into `main`.

The Team Lead must also contribute individually by creating a personal feature branch, making at least two meaningful commits, opening a Pull Request, and participating in peer reviews.

## 8. Final Agreement

Every team member is expected to follow these rules and contribute fairly.

Our goal is not only to complete the project but also to learn how to collaborate effectively using Git and GitHub.

**Team Merge Masters — Collaborate. Review. Merge.**
