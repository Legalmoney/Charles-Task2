# Charles-Task2

# Git & Github Task

## Explain version control?
Version Control is a system that tracks and manages changes to source code and other digital assets over time, allowing developers to work collaboratively, experiment safely, and revert to previous versions if needed.

## Explain difference between git and github?
Git: A distributed version control system used to track and manage code changes locally while GitHub: A web-based platform that hosts Git repositories and provides collaboration features.

## List 3 other github alternatives?
* GitLab
* Gitbucket
* Gitea

## Explain the difference between Git Fetch and Git Pull
The Git Fetch command is used to fetch all changes from the remote repository to the local repository. It doesn't make any changes to the current working directory. It stores all the changes in a separate branch called the remote-tracking branch. git merge or git rebase command is used to merge these changes into our current working directory. While
Git Pull command is used to fetch all changes from the remote repository to the current working directory. It automatically try to merge or rebase them into our current working directory. It is the combination of git fetch and git merge or git rebase. It can generate merge conflicts if there are conflict changes between our local and remote branches.

## Explain in simple terms git rebase and the command for it?
Git rebase integrates changes by replaying your commits on top of the latest state of another branch, creating a cleaner, linear history.
Command (git rebase <base-branch>)

## Explain in simple terms git cherry-pick and the command for it
Git cherry-pick is a Git command that allows you to select a specific commit from one branch and apply it to another branch.
Command (git cherry-pick  <commit-hash>)