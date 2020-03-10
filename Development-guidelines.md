# Features

Before working on a new feature or bug fix, please checkout to the master branch and create a new branch with a descriptive name.

```
git checkout master
git branch put-name-here
```

# Commits

- Make sure your commit messages are descriptive -- this means anyone reading your commit should easily understand what was done
- Make sure your commit messages reference the appropriate GitHub issue number, like so:

`git commit -m "[#145] Add test to check insert method"`

# Merging

When your feature branch is ready to merged into master, open a pull request. Several members of the team will perform a code review, fix merge conflicts and subsequently merge the branch into master. Following this, the merged branch will be deleted.