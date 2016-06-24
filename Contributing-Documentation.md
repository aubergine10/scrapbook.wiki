> This is a rough draft for a dedicated docs contribution guide, with following objectives:
> 
> 1. Focus entirely on docs workflow to ensure clarity of process
> 2. Avoid some common rookie git mistakes (like the ones I made)
> 3. Clear guidance on applicable style guides (WIP)
> 4. Simplify workflow from contributor perspective - let CI handle the testing
> 
> Provide feedback here: https://github.com/eslint/eslint/issues/6465

# Contributing: Documentation

TODO: Intro text

## Step 1: Setup

If you haven't already done so:

* Sign the online [Contributor License Agreement](https://contribute.jquery.org/cla) (CLA) with your name and email
* [Fork](https://guides.github.com/activities/forking/) the [`eslint/eslint`](https://github.com/eslint/eslint) repository
* Clone the repository to your local machine (easiest way is with [Git Desktop](https://desktop.github.com/))
* Ensure your git [name](https://help.github.com/articles/setting-your-username-in-git/) and [email](https://help.github.com/articles/setting-your-email-in-git/) match those used to sign the CLA

If you're _not using Git Desktop_, you'll need to set up the remote upstream. Go to the command prompt and navigate to the folder where your `eslint` clone is, then enter the following command:

```
git remote -v
```

If you _don't_ see anything starting with `upstream`, enter the following command:

```
git remote add upstream git@github.com:eslint/eslint.git
```

## Step 2: Editing

Before you start a new batch of edits, always create a new [branch](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) that's based on the `upstream` (main `eslint` repository) `master` branch.

### Create branch

```
git fetch --all --tag
git pull upstream master
git push origin master
git checkout -b my_branch_name -t origin/master
```

> `SSH Key Audit` error? [See this](https://help.github.com/articles/error-we-re-doing-an-ssh-key-audit/).

### Style guide

Now you can add or edit documents, which are written in [GitHub Flavoured Markdown](https://guides.github.com/features/mastering-markdown/) (GFM).

If you haven't already done so, review the style guides:

* [Markdown Style Guide](Markdown Style Guide) - linting rules we apply to GFM
* [Rule Style Guide](Rule Style Guide) - additional guidance for rule documentation

Because we have a review process (Step 3), keep your edits focussed, ideally on a single file. This will make it easier to do perform additional changes that may arise during the review process.

If you are editing multiple files, for example to apply consistent text patterns, limit edits to at most 8 files per branch. The smaller the batch, the easier the review process.

### Commit changes

Once you are happy with your edits, commit them to your branch:

```
git add -A
git commit -m "Summary of what changed"
git fetch --all --tag
git pull --rebase upstream master
git push origin my_branch_name
```

> **Tip:** If you have GitHub desktop installed, you can use it instead of the commands above - it provides a clear list of changed files, allowing you to preview the diffs, and a nice interface for entering the commit message.

## Step 3: Review 

After committing your branch, you are now ready to send us a Pull Request (PR). This is a formal request for us to review your changes and ultimately merge them in to the main ESLint project.

### Pull request

In a browser, go to your fork of the ESLint repository. Above the file list, you should see a prompt to create a pull request for your branch which looks something like this:

TODO: image

Use the following pattern for the PR title:

```
Docs: Summary of changes (refs #issue)
```

The summary line _must_ start with `Docs:`, and _must_ be <= 72 characters.

Optional: Reference an existing issue, for example `(fixes #1234)` or `(refs #5678)`.

### Validation tests

Having created a pull request, automatic tests will check for some [common mistakes](Pull Request Troubleshooting).

Each time you [commit updates](#commit-updates) to your branch, the tests will start again automatically.

Once all the tests are passing, you'll see something like this:

![PR Tests Pass](pr-test-pass.png)

### Review process

Having passed the automatic tests, the main review process can start. Members of the ESLint team will review your changes, providing feedback where necessary. During this process you may need to [commit additional updates](#commit-updates).

Once the team are happy with your contribution, they can merge the changes in to the main project.

### Commit updates

If you need to make changes to your pull request: 

First, check out the branch again (this ensures it's always based on the upstream master):

```
git fetch --all --tag
git pull upstream master
git push origin master
git checkout my_branch_name -t origin/master
```

Then make your changes.

Finally, commit your changes:

```
git add -A
git commit --amend --no-edit
git fetch --all --tag
git pull --rebase upstream master
git push origin my_branch_name -f
```

The commit will automatically be added to your pull request, causing the automatic tests to restart in the process.