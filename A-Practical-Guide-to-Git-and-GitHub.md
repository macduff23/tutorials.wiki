------

# The Basics

We're going to assume in this article that you have at least some experience with git and what it does.

## Install Git

Whether you're on Windows, OS X, or a *nix system, you should have git installed. Windows and OS X users can get git from [http://git-scm.com/](http://git-scm.com/)

Otherwise on linux (depending on your flavor) you can run something of the form:

```
sudo apt-get install git
sudo yum install git 
```

## Using GitHub for Git 

The GitHub Mac/Windows app is very helpful if you're new to GitHub. To download it, go to [https://desktop.github.com/](https://desktop.github.com/)  For more information, see [https://help.github.com/desktop/](https://help.github.com/desktop/)

Even if you use the desktop app, it's helpful to use the command line to check branch status.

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

---------

# Resolving Merge Conflics

Occasionally git will identify a conflict between two sets of work on the same branch.

When this happens, git will add lines of characters around the two conflicting blocks of text.

To review and resolve the conflicts using oXygen (or your default editor), choose "Open with External Editor." When you're finished, the changes will be ready to commit. Here's a short YouTube video showing how to resolve a basic merge conflict (logon with your google apps Hortonworks account). 

Summary:

Open the affected file(s) in Oxygen (text view).
Look for the conflict area(s). You'll see two blocks of text delineated by `<<<<<<<HEAD`, `=======`, and `>>>>>>>` followed by the commit ID and commit message. Here's an example:

```
<<<<<<< HEAD
original text

=======
revised text

>>>>>>> 43df997... Remove Storm-slider references from YARN RM (BUG-47447)
```

Review the text, talk with other writer(s) working on the book if necessary, and figure out how to resolve the conflict(s).
After editing the text, remove the `<<<<<<<`, `=======`, and `>>>>>>>` lines.

- **Search** the file for other markers. Make sure all conflicts are resolved.
- **Save** the file.
- **Commit** your changes.
- **Sync**, and (assuming there are no more conflicts) build your book.


---------

# Useful Git Commands

If you choose to use the command line for git and GitHub, here are some useful commands.

Note: Several git command-line operations (such as revert) will let you customize a comment for the operation. It'll launch your default editor, which is probably something like `vi`.

To exit without changing the default comment, press Esc, and then :q (for quit), and then Enter.

To change the default editor to something like TextWrangler or Sublime Text, use the git config core.editor command (https://help.github.com/articles/associating-text-editors-with-git/).

- Check which branch you're on and what state your files are in.  Do this often.

```
git status
```

You'll get a response that looks something like this:

```
# On branch hdp
# Changes not staged for commit: 
# (use "git add <file>..." to update what will be committed) 
# (use "git checkout -- <file>..." to discard changes in working directory) 
#
# modified: HDP1/Installing_HDP_HMC/ch_getting_ready.xml

no changes added to commit (use "git add" and/or "git commit -a")
```

Note: Files in a directory controlled by Git have one of four states: 

- **New** - A file that's in the directory controlled by Git, but Git doesn't know about it. You must let Git know you want it to be tracked by using the add command.
- **Unstaged** - A file that has changed since the last commit, either because it is new or because it has been modified.  
- **Staged** - A file that Git knows needs to be in the next commit 
- **Committed** - A file that Git has incorporated into the your local repository. When all your changes have been successfully committed to your local repository, status show you this: nothing to commit, working directory clean

- Start tracking a new file:

```
git add <filename>
```

- Stage and commit the files:

```
git commit -a
```

- Your chosen editor pops up for you to add an identifying message to the commit.  Be concise, but make the description useful.  You may need to know what was in this later. To skip the editor, use the -m option

```
git commit -a -m "Your identifying message"
```

Note: When fixing bugs in the docs, use the JIRA number in the message to easily identify what was being fixed and why. 

- If you want to get rid of changes you have made since your last commit, discard them:  

```
git checkout <filename>
```

- If you want to keep the changes you have made, but not commit them yet:
```
git stash
``` 

- This sets your working directory to clean (nothing to add or commit). To get the changes back from stash:

```
git stash apply
```

- List commits with identifiers and identifying messages:
```
git log
```

- To revert a change you have already committed, you actually make a new commit that overwrites it:

```
git revert <the identifier for the commit you want to back out>
```

Note: You must commit, discard, or stash any changes before you go to a different branch.

- Check what other branches are available in the repo:

```
git branch
```

- Tell Git to display a different branch:

```
git checkout <branch-name> <-- which you can get from git branch
git checkout -b <branch-name> <–when it is a new branch, use -b
```

Use git status to make sure you are looking at the branch you want to be looking at before you begin editing.

- Tell Git to create a new branch off the branch you are on:

```
git branch <name you want the branch to have>
```

- Tell Git to create an annotated tag for reference:

```
git -a <name you want the tag to have> -m "some identifying message"
```

-----

## Making Sure Your Local Repo is Up-to-Date

After you have committed your changes to your local repo, you probably want to check the remote repo to see if anyone else has made changes.  The simplest way to do this:

```
git pull
```

## Push Your Text Changes to the Remote Repository

To push your locally committed changes to the remote repository, use:

```
git push <remote> <branch-name>
```

Notice the `<remote>`.  In Git you can have multiple remote repositories that you sync up with.  But there is always one that is the main repository, called the origin.  When you cloned the RTFM_Docs repository, your origin was set to github. So a simpler version of this for us is:

```
git push origin <branch-name>
```

## Push Your Branches and Tags to the Remote Repository

If you have created one or more tags or branches on your local repository that you would also like to have in the remote repository, you have to push them explicitly.  The git push command does not push them automatically when you push files.  

To push a tag:

```
git push origin <name-of-new-tag>
```

To push a branch:

```
git push origin <name-of-new-branch>
```

## Additional commands and options

```
git add -A
git commit -a -m “This is the description of what I’m checking in.”
git pull --rebase origin <the branch name>
git push origin <the branch name>
```

The `-A` and `-a` options apply the add and commit to all changed files in all subdirectories, so you can run the add and commit from the RTFM_Docs folder without specifying file paths.

The `pull --rebase origin <branchname>` command pulls the latest versions of files from trunk, and puts your changes on top of those latest versions, so you don’t have to worry about merging.
