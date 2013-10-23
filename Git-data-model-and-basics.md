Huh?
====
So what exactly did you do when you clicked the `Fork` button and then executed the `clone` command? To explain this, let's first dive into the git's data model and define a few important terms.

Data model
==========
Here's a few important terms:

* **repository** - the entire contents of a project. In our case, that is the `bootcamp-git` folder living on your computer, or your `bootcamp-git` repository on github.

* **commit** - a snapshot of the entire project at a specific point in time. A commit is usually identified by a random string (called a **hash**, e.g. `0fb4cde`). Each commit encapsulates a set of changes to a set of files (these changes are collectively called a **diff**). Git gives us a nice way to see exactly what changes we make to files, and commits allow us to revert back to a previous snapshot in history. 

* **remote** - another repository that your project knows about. As an example, if you `cd bootcamp-git` on your local copy, and then type `git remote -v`, that will list all the remote repositories that your local repository knows about. If you followed our directions, you should have something called `origin` that points to your repository on github. ![remote](https://dl.dropboxusercontent.com/u/24335954/bootcamp-images/remote.png)

* **branch** - a chain of commits associated together into one logical line of development. By default, all repositories start with a branch called `master`. If you are currently on `master` and you make a commit, you've advanced `master` forward by one commit. Engineers typically use a `branch` to keep all the changes for a new feature together, and then when they're ready, merge back into the mainline. As an example, our `bootcamp-git` repository looks like this: ![branches](https://dl.dropboxusercontent.com/u/24335954/bootcamp-images/branches.png) In this example, `origin/master`, `master`, `merge-exercise`, and `origin/merge-exercise` are all branches in our repository. `master` and `merge-exercise` diverged from commit `4b40046 - Adding aliases`. 

Git Environments
==================
When you work with git, there are 4 key environments that you should be aware of.

1. **local file system** - files on your local machine and all their modifications. Changes only in your local file system are not yet snapshotted by git.
2. **staging area** - changes that will be snapshotted the next time you run `git commit`. To add the changes in a file to the staging area, use `git add`.
3. **local repository** - local history of all the changes to a project. To create a snapshot, use `git commit`, which will take everything from the staging area, and create a commit into your local repository.
4. **remote repository** - history of all the changes to a project, possibly living on an entirely different machine (e.g. github). To sync your local and remote repositories, use `git push` and `git pull`.

Here's a diagram that summarizes the environments and the commands to move objects between the environments:
![environments](https://docs.google.com/drawings/d/1teiOY4vOKWXG1WlkZDw2FVSK0kVaV8DtQTlRnX9wZio/pub?w=648&h=491)

Basic git workflow
==================
We'll walkthrough a sample workflow of how to use git.

## git status
You edit some files `foo.c` and `bar.c` in your local directory. When you save these changes, these changes are reflected in your `local file system`, but git has not snapshotted these changes yet. To display a list of files that you have changed:

    `git status`
![git status](https://dl.dropboxusercontent.com/u/24335954/bootcamp-images/status.png)

## git diff
To view the changes in your local file system: `git diff`. To view the changes in a specific file, use `git diff FILE`

![git diff](https://dl.dropboxusercontent.com/u/24335954/bootcamp-images/diff.png)

## git add FILE
Next, we want to add the changes in our files to the **staging area** to prepare our commit. To add a file to the staging area, us `git add FILE`. To remove a file from the staging area, use `git reset FILE`.

![git add](https://dl.dropboxusercontent.com/u/24335954/bootcamp-images/add.png)

## git diff --staged
To view the changes in the staging area, use `git diff --staged`. Use this to actually see what changes are actually going into your commit.

## git commit
Next, let's take a snapshot of these changes and save it into our history.

    git commit -m "COMMIT MESSAGE

![git commit](https://dl.dropboxusercontent.com/u/24335954/bootcamp-images/commit.png)

That will take all the changes from the **staging area** and snapshot them into our **local repository**. Running `git commit` without the `-m` option will open the default editor (typically `vim`) and allow you write a commit message.

It is good practice to write descriptive commit messages to help you and other people on your project understand what changes are in the commit.

## git log
View the history of all your changes. To see a prettier version, use:

    git log --graph --oneline --branches --decorate --all

![git log](https://dl.dropboxusercontent.com/u/24335954/bootcamp-images/log.png)

## git push REMOTE_NAME BRANCH_ON_REMOTE
Note that your local repository and remote repository typically each have a branch called `master`, but they are not necessarily in sync with each other. For example, you may have commits on your local machine that you have not yet pushed to github. To sync your changes with a remote repository (e.g. your github repository), use:

    git push origin master

![git push](https://dl.dropboxusercontent.com/u/24335954/bootcamp-images/push.png)

This command will take all the commits on your current local branch (typically `master`, but doesn't have to be. To see what branch you are on, use `git branch`) and push them to the specified branch on the remote (in this case, we push to the `master` branch on the remote called `origin`). 

## git pull REMOTE_NAME BRANCH_ON_REMOTE
If you are working with other people on the same repository, they may have pushed commits to the shared remote repository. To fetch these changes and merge them with the commits you currently have on your machine:

    git pull origin master

![git pull](https://dl.dropboxusercontent.com/u/24335954/bootcamp-images/pull.png)

This will (1) fetch any changes from the specified branch (in this case `master`) on the remote (in this case `origin`), and then (2) attempt to merge these changes with commits on your current branch.

This command may result in merge conflicts. We'll have an exercise later to resolve merge conflicts.

**NOTE:** `git pull origin master` is actually shorthand for these commands:

    git fetch origin        # fetch new commits from the remote, but don't merge
    git merge origin/master # attempt to merge the origin/master branch with the current branch

Recap
=====

1. `git branch` What branch am I on? Typically `master`.
2. Make changes to files
3. `git status` What files have changed?
4. `git diff` What are my changes?
5. `git add FILE` Prepare a file to be committed by adding a file to the staging area
6. `git reset FILE` If you want to remove a file from the staging area
7. `git diff --staged` What changes will be committed?
8. `git commit -m "commit message"` Snapshot these changes into history. Use `git commit --amend` to edit an existing commit that you have not pushed yet.
9. `git log` View history. More useful: `git log --graph --oneline --branches --all --decorate`. We'll show you how to setup an alias for this long command in a bit.
10. Repeat 2-9 several times, making several commits.
11. `git pull origin master` Fetch any changes from the `master` branch on the `origin` remote repository, and merge them with the commits on my local branch.
12. Fix any merge conflicts.
13. `git push origin master` Push all my local commits from my current branch to the `master` branch on the `origin` remote repository.

Finish Bootcamp
===============
Go back to the [main page](Home).