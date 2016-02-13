# Updating Tutorials for new versions of HDP

Technology advances fast. We want to stay on-pace with the rate at which HDP/HDF are released. In order to do so we need to set a few guidelines to how to properly keep our set of tutorials organized for the releases of HDP for which they are compatible.

I want to outline a few cases for updating the tutorials for newer versions of HDP, and how to handle them.

- [Tutorial is already contained within the main hdp/hdf lines](https://github.com/hortonworks/tutorials/wiki/Guide-to-Updating-Tutorials-for-New-Versions#case-tutorial-is-in-a-main-branch)
- [Tutorial is part of an old hdp/hdf branch](https://github.com/hortonworks/tutorials/wiki/Guide-to-Updating-Tutorials-for-New-Versions#case-tutorial-is-in-an-old-branch) (i.e. `hdp-2.1`)
- [Tutorial is brand new](https://github.com/hortonworks/tutorials/wiki/Guide-to-Updating-Tutorials-for-New-Versions#case-tutorial-is-brand-new)

### Case: Tutorial is in a main branch

If the above is the case, then the only action that needs to be taken is to simply update the tutorial that is already in the main branch and make the pull request against the main hdp/hdf branch

The steps you should take to properly update the tutorial:

1. Create an issue stating that this tutorial needs to be updated for a new HDP version (state the version as well
2. On your local machine, make the updates necessary for the tutorial (on a new temporary branch)
3. Before committing, make sure to **reference the issue number** in the commit message or description.
4. Make the pull request and merge, or let someone else merge. Once merged close the issue.
5. Delete the branch (if it wasn't on a fork)

Congratulations! Tutorial updated!

### Case: Tutorial is in An Old Branch

In this case, our procedure is similar to the above. However this time you just need to make your pull request against the main hdp/hdf branch because we want the the updated version of the tutorial with all of the most recent ones as well.

You must follow these steps below:


1. Create an issue stating that this tutorial needs to be updated. Make sure to make this issue **descriptive** of what needs to be fixed to be compatible with new HDP versions.
2. On your local machine create a new temporary branch make the required changes for the tutorial.
4. Before committing, make sure to **reference the issue number** in the commit message or description.
5. Make a pull request against the main hdp/hdf line (depending on tutorial)
6. Merge (or wait to get merged) then close the issue if it wasn't closed already.


### Case: Tutorial is Brand New

In this case, simply just create a new branch or fork for the new tutorial. Create the tutorial, then make a pull request agianst the main hdp/hdf branch

You should follow these steps below:

1. Create an issue stating you're making a neew tutorial with a brief overview
2. If you haven't created a fork/branch already do so.
3. Create your tutorial with appropriate assets/markdown files
4. Create a pull request against the main hdp/hdf lines
5. Merge (or wait for a merge) then close the issue if it hasn't been closed already. You should reference the pull request when closing.


That's all, folks!
