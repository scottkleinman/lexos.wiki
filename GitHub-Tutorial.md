## Installation

If you do not have git installed on your machine, visit the [GitHub git installation guide](https://github.com/git-guides/install-git) to do so

## Cloning the repo

To clone the repo, in the command prompt, `cd` to the folder you wish to clone the repo to, and run the command `git clone https://github.com/scottkleinman/lexos.git`.

## Committing and Pushing

When you are ready to commit changes, there are a few steps to go through: 

1. run `git status` to see which files on your local repo have had changes made to them
2. run `git add` to stage specific files to be committed. Add individual file names after `git add` to indicate which files to be staged, or run `git add --all` to add all changed files.
3. run `git commit` to commit the changes to the local repo. Add `-m "your title" -m "your description"` to add a title and description to the commit.
>Note: If you are intending to push to a branch that other people are also working on (i.e. main) you should pull from the github repo before pushing
4. run `git push origin branch_name` \(e.x. main\) to push commits to the github repo. 

## Pulling

To pull the most recent changes from the github repo, run the command `git pull origin branch_name`.

## Branching

When making changes to a GitHub project, you usually do not want to make changes directly to the main to avoid critical mistakes and to have main always be a working version of the code. For this purpose we use branches.  

`git branch` gives a list of the names of all local branches. `git branch -a` will include remote branches in the list.  
to create a new local branch, run `git branch branch_name`  
to move to an existing branch, run `git checkout branch_name`  
  
While working in a branch commands function exactly the same as in main (except you would be pushing/pulling to that branch instead of main).  
You do not want to have your branch be significantly behind main, so you will want to periodically pull from the remote main into your local main, move to the branch you are working on, and run `git merge origin main` to bring the branch up to date with main. Conflicts may arise between main and your branch when you do this, so those will need to be resolved. Visual Studio Code has an intuitive ui to help manage resolving conflicts.  
  
When you are ready to merge you branch into the main branch the best way to do so is on GitHub. Make sure to push your final changes to the branch the navigate to the repo on GitHub. On the main page of the repo there should be a message saying:  
 "you recently pushed branches:"  
branch_name (time since branch was pushed)  
There should be a button attached to the message that says "Compare & pull request." Clicking that will allow you to create a request for the branch to be merged into the main branch. Give the request a title and a good description of the changes made, then click create pull request.  
  
If the recently pushed branches message does not appear, you can still create the pull request. Navigate to pull requests tab of the repo and click on the new pull request button. From here there will be two branch names separated by a left-pointing arrow. Make sure the branch on the left is main, and the branch on the right is the branch you wish to merge. Click "create pull request" which will bring you the screen to add a title and description.

## Video Tutorials

If you would like to practice git, here are some useful video tutorials you can follow along with:  
>Note: These videos are not associated with the Lexos team in any way, they are just helpful tutorials we have found online
  
[Tutorial by Corey Shafer](https://www.youtube.com/watch?v=HVsySz-h9r4)  
[Tutorial by freeCodeCamp.org](https://www.youtube.com/watch?v=RGOj5yH7evk)