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

* Set up your [development environment](http://eslint.org/docs/developer-guide/development-environment)
* Sign the online [Contributor License Agreement](https://contribute.jquery.org/cla) with your name and email
* Ensure your git [name](https://help.github.com/articles/setting-your-username-in-git/) and [email](https://help.github.com/articles/setting-your-email-in-git/) match that of the CLA

## Step 2: Editing

Before you start a new batch of edits, you should always create a new [branch](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) that's based on the `upstream` (main `eslint` repository) `master` branch.

### Create branch

```
git checkout master
git pull --rebase upstream master
git checkout -b your_new_branch_name
```

> If you get an `'upstream'` error, follow [these instructions](http://eslint.org/docs/developer-guide/development-environment#step-3-add-the-upstream-source). If you get an `SSH Key Audit` error, follow [these instructions](https://help.github.com/articles/error-we-re-doing-an-ssh-key-audit/).

### Style guide

You are now ready to start editing the documents, which are all based on [GFM](https://guides.github.com/features/mastering-markdown/). If you haven't already done so, review the style guides:

* [Markdown Style Guide](Markdown Style Guide) - linting rules we apply to GFM
* [Rule Style Guide](Rule Style Guide) - additional guidance for rule documentation

Because we have a review process (Step 3), keep your edits focussed, ideally on a single file. This will make it easier to do perform additional changes that may arise during the review process.

If you are editing multiple files, for example to apply consistent text patterns, limit edits to at most 8 files per branch.

### Commit changes

Once you are happy with your edits, commit them to your branch:

```
git add -A
git commit
```

> **Tip:** If you have GitHub desktop installed, you can use it instead of the two commands above - it provides a clear list of changed files, allowing you to preview the diffs, and a nice interface for entering the commit message (see below).

We use the following pattern for the commit message:

```
Docs: Summary (issue ref)

More details here if necessary
```

The summary line _must_ start with `Docs:`, _must_ be 72 characters or less in length. If your edits relate to an existing issue you can reference it in parentheses, for example `(fixes #1234)` or `(refs #5678)`.

## Step 3: Review 

After committing your branch, you are now ready to send us a Pull Request (PR). This is a formal request for us to review your changes and ultimately merge them in to the main ESLint project.

### Pull request

In a browser, go to your fork of the ESLint repository. Above the file list, you should see a prompt to create a pull request for your branch which looks something like this:

TODO: image

### Validation tests

Having created a pull request, automatic tests will check for some common mistakes.

> The problem blocks below could be moved to separate page to aid linking and reduce clutter in this doc.

**Problem: Commit Message**

You'll see something like this:

![Commit Message Error](pr-commit-message.png)

> **Important:** Documentation-only update summaries _must_ start with `Docs:` (_not_ "Fix:" or "Update:"). 

You can fix this via your web browser - click on the "Commits" tab at the top of your pull request:

![PR tabs](pr-tabs.png)

Then edit either the title or description as necessary.

**Problem: jQuery Foundation CLA**

You will see something like this:

![PR jQuery CLA](pr-jquery-cla.png)

Assuming you signed the CLA, the most likely problem will be a mismatch between the name/email you signed with and those associated with your GitHub account. Follow the links in the error message for instructions on how to resolve the issue.

**Problem: Continuous Integration**

You will see something like this:

![PR Tests Fail](pr-test-fail.png)

In almost every case this will be due to markdown formatting:

* In the AppVeyor panel, click the "Details" link on the left
* Scroll to the bottom of the resulting page and look for "Validating Markdown Files", an example is shown below:

![Markdown Error Example](markdown-error-example.png)

You can reference the error ID (e.g. `MD031`) in our [Markdown Style Guide](Markdown Style Guide) to find out what changes to make.

**Restarting tests**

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
git checkout master
git pull --rebase upstream master
git checkout your_existing_branch_name
```

Then make your changes.

Finally, commit your changes:

```
$ git add -A
$ git commit --amend --no-edit
$ git push origin your_existing_branch_name -f
```

The commit will automatically be added to your pull request, causing the automatic tests to restart in the process.