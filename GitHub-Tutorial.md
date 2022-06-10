## Installation

If you do not have git installed on your machine, visit the [GitHub git installation guide](https://github.com/git-guides/install-git) to do so

## Cloning the repo

To clone the repo, in the command prompt:  
1. `cd` to the directory you wish to clone the repo to
2. run `git clone https://github.com/scottkleinman/lexos.git`.

## Committing and Pushing

When you are ready to commit changes, there are a few steps to go through: 

1. run `git status` - Shows which files in your local repo have had changes made to them as well as their stage status: red for not staged, green for staged
2. run `git add file_name` - stages specific files or folders to be committed.  
      `git add --all` - stages all changed files.
3. run `git commit -m "your title" -m "your description"` - commits the changes of staged files to the local repo. Always add a title and description to the commit.
>Note: If you are intending to push to a branch that other people are also working on (i.e. main) you should pull from the github repo before pushing
4. run `git push origin branch_name` - push commits to the github repo. 

## Pulling

To pull the most recent changes from the github repo, run the command:  
 `git pull origin branch_name`

## Branching

When making changes to a GitHub project, you usually do not want to make changes directly to the main to avoid critical mistakes and to have main always be a working version of the code. For this purpose we use branches.  

`git branch` - gives a list of the names of all local branches.  
`git branch -a` - gives a list of the names of all local and remote branches.  
`git branch branch_name` - creates a new local branch.  
`git checkout branch_name` - move to an existing branch.  
`git merge branch_name`- merge local branch branch_name into the branch you are currently in.  
    
>You do not want to have your branch be significantly behind main, so you will want to periodically pull from the remote main into your local main, move to the branch you are working on, and run `git merge main` to bring the branch up to date with the remote main. Conflicts may arise between main and your branch when you do this, so those will need to be resolved. Visual Studio Code has an intuitive ui to help manage resolving conflicts.  
  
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