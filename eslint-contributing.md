## General workflow

Via: @ilyavolodin

How do you update your local repository? Here's what you should do (assuming you are on master)

```
git remote add upstream git@github.com:eslint/eslint.git (or https if you don't have certificate setup)
git fetch --all --tag // fetch all of the changes from both origin and upstream
git pull upstream master // pull only the changes from ESLint master branch. You should not have any changes on your local master
git push origin master // update your fork 
git checkout -b your_new_branch_name // create a new branch and switch to it
git add -A // add all of the updated files
git commit -m "Commit message for your checkin" // commit your files
git push origin your_new_branch_name // push only current branch
create PR on github
```

If you want multiple commits per PR, then repeat last 3 steps (before creating PR on github). If you need to pull changes from eslint repository do the following on your_new_branch_name

```
git fetch --all --tag // fetch all of the changes from both origin and upstream
git pull --rebase upstream master // rebase your current branch on top of the current ESLint master
git push origin your_new_branch_name // update your fork's branch
```

If you want one commit per PR, you have to create a new branch for each commit. Also it depends where you create branch from, you should always create your new branches from master, otherwise you will pull the changes from the branch you are currently on into a new branch.

## Digging out of a mess

Via: @kaicataldo

If you've messed up your branches, eg. by forgetting to start from `master` and instead started a new branch from an earlier branch, you can ["cherry pick"](https://git-scm.com/docs/git-cherry-pick) commits in to new branches.

```
git checkout master
git checkout -b your_new_branch_name
git cherry-pick put_commit_hash_here
git push origin your_new_branch_name
```