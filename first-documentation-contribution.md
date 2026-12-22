# Make a first documentation contribution

This walkthrough uses a fictional broken link as an example. It shows one way to propose a small documentation fix on GitHub without using a terminal. You need a GitHub account to open a pull request. Projects and GitHub's interface can differ, so follow the project's own instructions if they conflict with this guide.

## 1. Find a useful, appropriate change

Start with a project you use or want to understand. Read its README, contribution guide and code of conduct if present. Check whether it accepts documentation changes and whether an issue or pull request already covers your idea. For anything beyond an obvious small fix, ask in the project's preferred place before spending time on it.

For example, imagine an installation guide links to a page that no longer exists. Open the link to confirm the problem; a temporary outage or a redirect is not necessarily a broken link. Find the current authoritative page and check that it actually contains the intended instructions. Do not add a change just to make a contribution.

## 2. Prepare the change

Keep the scope small: in this example, update the single link and any description that would otherwise be misleading. Record what you observed and how you checked the replacement. If you cannot verify the right destination, report the problem instead of guessing. Follow the project's instructions for reporting it.

### Practice with a Markdown link

Many documentation files use Markdown. In `[Install](old-guide.md)`, the text in square brackets is the visible label; the text in parentheses is the destination. The filenames are fictional. Try changing only the destination to `install.md` without changing the label. Your result should be `[Install](install.md)`. For a real edit, verify the replacement and preview the rendered link.

For more on links and other formatting, see [GitHub Docs: Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

## 3. Edit and propose it on GitHub

Open the relevant file in the original repository and choose the pencil icon to edit. If you do not have write access, GitHub will offer to create a fork: your own copy of the repository. A change in your fork does not change the original project.

Make the focused edit and use Preview to check the rendered page. Choose Commit changes, write a descriptive commit message, and save the change on a branch in your fork. If you have write access, use a new branch rather than editing the default branch directly. A commit records your change; it is not yet a pull request.

Return to the original repository and open Pull requests, then New pull request. If needed, choose to compare across forks. Set the base to the original project's target branch and the head to your fork and the branch containing your change. Review the diff to make sure it contains only the intended edit. GitHub may also offer a Compare & pull request shortcut.

### Read the diff

A diff compares the proposed branch with the base. In Files changed, a minus line shows what is removed and a plus line shows what is added; nearby unchanged lines provide context. For this fictional link fix, `- [Install](old-guide.md)` followed by `+ [Install](install.md)` means the link text stays the same while its destination changes. The example filenames are placeholders, not verified links.

Check the file names and every changed line against your goal, then preview the Markdown and open the actual replacement link. If the diff also deletes a setup paragraph you did not mean to remove, restore it before submitting. If you cannot explain a change, investigate it or ask for help instead of submitting it.

## 4. Describe and check your proposal

Use the project's pull request template if it has one. Explain what changed, why it helps and what you checked. Link the relevant issue if there is one. A fictional example might look like this, but replace it with your real observations:

**Title:** Update the installation guide link

**Summary:** Replace the link to the old installation page with the current documentation page.

**Why:** The old link returns a 404, so readers cannot reach the instructions.

**Checks:** Opened the old and new links and previewed the updated Markdown.

Only claim checks you actually performed. Run any checks required by the project and mention anything you could not verify. Submit the pull request only when you are ready for it to be public.

## 5. Respond to review

Maintainers may request changes, ask questions, or decline the proposal. Reply respectfully and make requested edits if you agree. Further commits to the same branch normally appear in the existing pull request; you do not need a new one. If a check fails, read its output and ask for help with the specific failure if needed.

To update the proposal in the browser, find the head repository and branch shown near the top of the pull request (for example, `yourname:fix-link`). Open that repository, select that branch from its branch menu, open the file and choose the pencil. Preview the revision, then commit it to the same branch, not a new one. Return to the pull request and check its commits and Files changed. If the update is missing, check that the repository and branch match the pull request's head.

Reply in the relevant review thread to say what you changed, or ask a specific question if the feedback is unclear. For example: "Updated the link text to match the destination and checked the preview." Follow the project's convention for resolving threads or requesting another review. If a check fails, open its details, report the specific failure and ask for help rather than claiming it passed.

### If GitHub reports a merge conflict

If GitHub reports a conflict, it cannot automatically combine the base and head branches; your pull request is not necessarily rejected. Read the conflicting changes and the project's instructions before acting. GitHub's browser editor can resolve some simple line conflicts, but it merges the entire base branch into the head branch. [GitHub Docs: Resolving a merge conflict on GitHub](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/resolving-a-merge-conflict-on-github) explains the steps and when the command line is needed. If you are unsure which changes to keep, ask for help rather than discarding someone else's work. After resolving, recheck Files changed and any required checks.

Want to practice the mechanics first? Try the GitHub Skills exercise linked from the [learning path](README.md). For suggestions to this collection, see [CONTRIBUTING.md](CONTRIBUTING.md).
