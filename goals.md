# Merge Masters Learning Goals

By the end of this challenge, each team member should be able to complete these six tasks independently.

## Working with Git

1. **Clone the team repository.** Use `git clone` to make a local copy, then check that `git remote -v` points to the Merge Masters repository.
2. **Create a personal branch.** Start from an up-to-date `main`, create a `feature/name-surname` branch and confirm its name with `git branch --show-current` before editing.
3. **Make meaningful commits.** Split the work into at least two changes. Review each one with `git diff --cached` and write a commit message that explains what changed.

## Collaborating on GitHub

4. **Open a pull request.** Push the feature branch, explain the purpose of the change and check the **Files changed** tab for unintended edits.
5. **Review a teammate’s work.** Check a pull request against the assignment and leave specific feedback. For example, if a link in the README is broken, identify the link and suggest the correct path.
6. **Sync the final version.** Once all approved changes are merged, run `git switch main` and `git pull --ff-only origin main`. Use `git ls-files` to confirm that all five required Markdown files are present.
