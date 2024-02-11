# Git Guidelines

## Table of Contents
- [Branches](#branches)
- [Creating a New Branch](#creating-a-new-branch)
- [Commit Messages](#commit-messages)
- [Pull Requests (PRs)](#pull-requests-prs)
- [Before Merging](#before-merging)

## Branches
- `main`: Ready for production. Merge only via PR from `dev` branch.
- `dev`: Main development branch. Merges from task, feature, and bug branches.
- `TASK-#`: For specific tasks. Name it as `TASK-TaskNumber/Description`.
- `US-#`: For new features. Name it as `US-UserStoryNumber/Description`.
- `BUG-#`: For bug fixes. Name it as `BUG-BugNumber/Description`.
- `SPIKE-#`: For spikes. Name it as `SPIKE-SpikeNumber/Description`.

## Creating a New Branch
Branch from `dev` to access features in development but not yet in `master`.
1. Switch to `dev` and update:
```
git checkout -b dev
git pull
```
2. Create and switch to your new branch based off of `dev`:

```
git branch BRANCH-TYPE-#/Name-of-Branch
git checkout -b BRANCH-TYPE-#
```
Example: TASK-1/Beaudelaire-PR

## Commit Messages
Follow the [conventional commits specification](https://www.conventionalcommits.org/en/v1.0.0/).

Example: For more on commit messages, see [here](https://chris.beams.io/posts/git-commit/).

## Pull Requests (PRs)
1. Create a PR from your branch to `dev` (or `master` from `dev`).
2. Use the following template for your PR description: This PR closes #IssueNumber
3. Resolve merge conflicts if any.
4. Require at least 2 teammate approvals.
5. Merge only after ensuring safe integration with `dev`.

## Before Merging
Clean up your commits:
- Adhere to the [commit message format](#commit-messages).
- Squash commits, retaining only necessary messages.
- Merge only after meeting acceptance criteria (AC).