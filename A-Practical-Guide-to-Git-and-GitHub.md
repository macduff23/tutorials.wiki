------

We're going to assume in this article that you have at least some experience with git and what it does.

## Install Git

Whether you're on Windows, OS X, or a *nix system, you should have git installed. Windows and OS X users can get git from [http://git-scm.com/](http://git-scm.com/)


## Using GitHub for Git 

The GitHub Mac/Windows app is very helpful if you're new to GitHub. To download it, go to [https://desktop.github.com/](https://desktop.github.com/)  For more information, see [https://help.github.com/desktop/](https://help.github.com/desktop/)

Even if you use the Mac app, it's helpful to use the Terminal app to check branch status.

At the start of each editing session:

- Open the Mac terminal or Windows command prompt and change directory (`cd`) to your local copy of the repository.
- Run a `git status` command. 

It should return something like:
 
```
  On branch hdp
  Your branch is up-to-date with 'origin/hdp'.
  nothing to commit, working directory clean
```

If it says that your branch is behind, others have made changes since you last sync'd:

```
Your branch is behind 'origin/hdp' by 1 commit, and can be fast-forwarded.
```
Important: To avoid later merge conflicts, bring your local repository up-to-date before editing files. Use the "Sync" button in the GitHub app (or git pull` on the command line).

Check to make sure that you're on the desired branch.

Commit your work frequently. Each commit is an identifiable unit that can be moved to another branch if necessary.

When you change branches using the GitHub app, use a `git status` command in the command line to make sure that the change is complete.

Sync and build your work at least once a day:

When you commit your work, it goes into your local copy of the repository.
When you sync your work, it goes into the remote repository. Note: it will be picked up in subsequent builds unless the chapter (or book) is commented out of the build. Therefore, it's best to build after syncing, unless you're sure that your book is commented out of the build.