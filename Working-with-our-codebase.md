We follow the rules and guidelines established in the [Kajabi Git and GitHub documentation](https://www.notion.so/kajabi/Git-and-GitHub-fbba8a2f4db040ecb4844188039d2865) when working on bugs and feature requests.

In general, the main points are:
1. `master` is the primary development branch and source of truth
2. All work is performed in *new* feature branches off of `master.`
3. Feature branches should follow the [established naming format](#branch-naming)
4. Rebase  `master` onto your feature branch whenever possible. This will keep your branch current when it comes time to merge.
5. Avoid using the GitHub merge button. Instead, follow the merge pattern below.

---

NOTE: These instructions are intended for use from the command line (we recommend [iTerm](https://www.iterm2.com/)), though many of these flows can also be performed with a standalone GUI client such as [GitHub Desktop](https://desktop.github.com/), [SourceTree](https://www.sourcetreeapp.com/), or even with [certain code editors](https://code.visualstudio.com/), if necessary. We recommend using the command line before moving to a GUI, as there are nuances to certain commands that can be glossed over or confusing with a GUI — for example, rebasing.

If you aren't comfortable with [git or some of these commands](https://try.github.io/), do not hesitate to ask others for assistance.

## Branch naming
Branch names should follow the pattern `jad-1005_some_feature_description`, where
* `jad`: your initials
* `1005`: the issue number for the feature on GitHub
* `some_feature_description`: a brief description of the update or feature

## Issues
We strongly recommend beginning any development work from a new or existing [Issue](https://github.com/Kajabi/sage/issues). One method to do so is by converting an Issue to a Pull Request (PR) using [hub](https://hub.github.com/).

### Converting Issues to Pull Requests
1. Install [hub](https://hub.github.com/)
2. Convert an Issue with  `<issue number>` , into a draft PR using the command: `hub pull-request -d -i <issue number>`.

Be aware that this conversion process is one-way, meaning you cannot convert the PR back to an Issue afterwards.

See the Issues page for additional detail (coming soon).

## Pull Requests and merging your work
The following flows should be used for all new work. Doing so prevents other features from being mingled with your own in the `master` branch — it creates a timeline/history on `master` that is easier to digest when tracking a feature's commits.

### Branch naming conventions

### Create a new branch
Base your feature branch off of `master`:
1. Check out `master`: `git checkout master`
2. Make sure you have the latest changes from `master` with `git pull --rebase origin master`
3. Create a new branch using the feature branch naming convention noted above: `git checkout -b jad-1005_some_feature_description`

### Create a pull request
Once you've begun new work, create a PR __as soon as possible__ in GitHub so your progress can be accounted for. Among other things, this helps ensure that other developers are not creating duplicating work in a different branch.

1. `git push -u origin jad-1005_some_feature_description` will push your local branch to GitHub
2. In the Sage GitHub repository, you should now see your branch listed near the top of the page with a "Compare & pull request" button.
  a. If you're following the [recommended flow of converting Issues to Pull Requests](https://github.com/Kajabi/sage/wiki/Working-with-our-codebase/_edit#issues), you'll 

### Get your branch ready for review

1. Push to GitHub so you can request code review:
	* `git push -u origin jad-1005_some_feature_description`
2. Rebase your branch on top of `master`:
	* `git checkout master`
	* `git pull --rebase origin master`
	* `git checkout jad-1005_some_feature_description`
	* `git rebase master`
3. Resolve conflicts if necessary
4. Push your feature branch back up to GitHub: `git push --force`

### Your PR is approved and ready to merge
* Merge your work  into `master`:
	* `git checkout master`
	* `git merge --no-ff jad-1005_some_feature_description`
	* `git push origin master`
* Delete local and remote feature branches when you are ready
	* `git branch -d jad-1005_some_feature_description`
	* `git push --delete origin jad-1005_some_feature_description` (If you receive the error `unable to delete 'branch-name': remote ref does not exist`, GitHub's delete-merged-branch bot has done this for you automatically.)
* At this point you can either wait for your changes to ride out with the next deploy the team kicks off, or if it's urgent (and you're comfortable doing so), you can [do the deploy yourself](https://github.com/Kajabi/kajabi-products#deploying-to-heroku).