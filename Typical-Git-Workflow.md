This is a guide to a typical Git workflow with Citra. It covers forking from the main repository, creating a branch, keeping your branch up to date with the main repository, resolving conflicts, and merging back into the main repository. It's not meant to be a hard-and-fast set of rules. However, if you following something along these lines, you'll be less likely to piss people off.

**Terminology**
* `upstream`: Main project repository (https://github.com/citra-emu/citra)
* `origin`: Your GitHub forked project repository (e.g. https://github.com/bunnei/citra)

**Before you begin**
* GitHub fork the project
* Clone your GitHub fork locally
 * `git clone https://github.com/your-username/citra.git`
* Set your `upstream` to the main project repository
 * `git remote add upstream https://github.com/citra-emu/citra.git`

**Create a new branch**
* Update your local `master` with `upstream/master` (if it's not a brand new GitHub fork)
 * `git checkout master`
 * `git fetch upstream && git rebase origin/master` or the equivalent `git pull upstream/master --rebase` (Note: `git pull upstream/master` is incorrect and may result in an undesired merge commit)
* Update origin/master with `upstream/master`, if you’d like
 * `git push origin/master`
* Create your branch from the latest master (Note: please format-branch-names-like-this)
 * `git checkout -b new-branch-name`
* Push your new branch to origin if you'd like
 * `git push origin new-branch-name`

**Scenario A: You did some work in your branch... Then, someone committed something to `upstream/master` that you want!**
* Make sure you're on your branch
 * `git checkout new-branch-name`
* Rebase upstream/master onto it. With the rebase, move all of your changes to the top, and put all of the new master changes immediately after where you branched from. The goal should be that the branch now appears as though you just created it, and then committed all of your new stuff.
 * `git rebase -i upstream/master`
* Resolve any conflicts, then update `origin/new-branch-name` if you'd like
 * `git push origin/new-branch-name --force`

**Scenario B: You did some more work in your branch... Then, someone committed something to `upstream/master` that conflicts with something you've been working on!**
* Repeat the previous step (interactive rebase `upstream/master` to your branch)
* Resolve any conflicts, then update `origin/new-branch-name` if you'd like
 * `git push origin/new-branch-name --force`

**Your branch is getting near completion, now you're ready for a pull request!**
* Repeat the previous step (interactive rebase `upstream/master` to your branch)
* Resolve any conflicts, then update origin/new-branch-name
 * `git push origin/new-branch-name --force`
* Create the pull request on GitHub to merge `origin/new-branch-name` into `upstream/master`

**Gracefully receive feedback from the team**
* Address each comment with a commit as needed

**Once your pull request is ready to be merged...**
* From your branch, interactive rebase to squash all of the new commits (as a result of the pull request feedback) into the commits that they were addressing
 * `git checkout new-branch-name`
 * `git rebase -i HEAD~n`
* Repeat the previous step (interactive rebase `upstream/master` to your branch)
* Resolve any conflicts, then update origin/new-branch-name
 * `git push origin/new-branch-name --force`
* Merge your branch in
  * Always merge to `upstream/master` using GitHub
  * If there are conflicts, you're doing it wrong :( Go back and try again.