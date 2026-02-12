# What do we use for version control
For this project we use Github as version control for our Unity project.

## Rules
The rules below are there to make sure everyone knows what is allowed and how you need to use Github.

### develop
This is our main branch. This branch is holy. It is `NOT ALLOWED` to work or `PUSH DIRECTLY` to this branch. This way the develop always has a playable project. If you want to merge your branch you need to create a pull request.

### Branch names
In this project we use the feature and hotfix branch names. When you create a mechanic or import art the branch need to start with feature/(name of the branch). If you need to fix a small issue you can create a branch called hotfix/(name branch). 

### pull requests
Because the develop is holy you need to make a pull request. When you create a pull request you select the right branch and ask reviewers to review your code, art or anything you changed. If one person reviewed it they can give permission to merge the branch with develop. 

NOTE: always merge develop inside your branch first before you merge your branch to develop to make sure that, if the merge breaks the game it's only on your own branch and not on develop. When it's broken fix it first before you merge it.



