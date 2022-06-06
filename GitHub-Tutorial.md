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