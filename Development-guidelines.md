# Features

Before working on a new feature or bug fix, please checkout to the master branch and create a new branch with a descriptive name.

```
git checkout master
git branch put-name-here
```
# Feature branches
Feature branches are essentially separate branches in the repo used to implement a single **feature**
- If you are going to be working on a new feature or user story, create a new branch
- If you are working on fixing a branch, create a new branch using the following convention: bugfix-whatyourefixing 

# Commits

- Make sure your commit messages are descriptive -- this means anyone reading your commit should easily understand what was done
- Make sure your commit messages reference the appropriate GitHub issue number, like so:

`git commit -m "[#145] Add test to check insert method"`

- Commits must be atomic -- this means every new fix or logical unit of work must be committed individually 


# Merging/pull requests

When your feature branch is ready to merged into master, open a pull request. Several members of the team will perform a code review, fix merge conflicts and subsequently merge the branch into master. Following this, the merged branch will be deleted.