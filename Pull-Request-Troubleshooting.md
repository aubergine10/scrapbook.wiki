> This is a rough draft of a PR troubleshooting guide, based mostly on the problems I've run in to as a rookie contributor to eslint.
> 
> Please provide feedback here: https://github.com/eslint/eslint/issues/6465

# Pull Request Troubleshooting

Some common problems and how to fix them when sending Pull Requests (PRs) to the ESLint project.

## Problem: Commit Message

You'll see something like this:

![Commit Message Error](pr-commit-message.png)

> **Important:** Documentation-only update summaries _must_ start with `Docs:` (_not_ "Fix:" or "Update:"), and they don't need to reference an issue.

You can fix this via your web browser - click on the "Commits" tab at the top of your pull request:

![PR tabs](pr-tabs.png)

Then edit either the title or description as necessary.

## Problem: jQuery Foundation CLA

You will see something like this:

![PR jQuery CLA](pr-jquery-cla.png)

Assuming you signed the CLA, the most likely problem will be a mismatch between the name/email you signed with and those associated with your GitHub account. Follow the links in the error message for instructions on how to resolve the issue.

## Problem: Continuous Integration

You will see something like this:

![PR Tests Fail](pr-test-fail.png)

### Code or config PRs

// TODO

### Documentation-only PRs

In almost every case this will be due to markdown formatting:

* In the AppVeyor panel, click the "Details" link on the left
* Scroll to the bottom of the resulting page and look for "Validating Markdown Files", an example is shown below:

![Markdown Error Example](markdown-error-example.png)

For more details on an error ID (e.g. `MD031`), see our [Markdown Style Guide](Markdown Style Guide).
