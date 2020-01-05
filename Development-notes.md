This describes a development process that works with this repo.

# Setup

Start with creating a fork by pressing the "Fork" button on the home page. This will create the fork in your account. Clone the fork in a local directory and set it up for development.

`Steps

       $ mkdir projects

       $ git clone https://github.com/XXXXXX/iptraf-ng

       $ cd iptraf-ng`

XXXXXX is replaced by your account name.

Add upstream and the PRs to the local workspace by editing the .git/config file:

`The .git/config file

    $ cat .git/config

    [core]

        repositoryformatversion = 0

	    filemode = true

	    bare = false

	    logallrefupdates = true

    [remote "upstream"]

	    url = https://github.com/iptraf-ng/iptraf-ng

	    fetch = +refs/heads/*:refs/remotes/upstream/*

	    fetch = +refs/pull/*/head:refs/remotes/upstream/pr/*

    [remote "origin"]

	    url = https://github.com/XXXXXX/iptraf-ng

	    fetch = +refs/heads/*:refs/remotes/origin/*

    [branch "master"]

	    remote = origin

	    merge = refs/heads/master`


The "remote upstream" stanza references the upstream repo and the PRs. Now get upstream.

`Steps
      $ git remote update`

## Making chages

When you want to make changes get the latest upstream changes, create a work branch that will become the PR. 

You will now have your fork and master in your workspace.

`Steps

      $ git remote update

      $ git checkout master

      $ git reset --hard upstream/master

      $ git checkout -b change-branch`

You now have the latest upstream changes in the branch that will become the PR. Make your changes, build and test. When ready:

`Steps

      $ git add your-changed-files

      $ git commit -s`

Edit the commit message with what the changes do. Next push the branch to your fork and create the PR.

`Steps

      $ git push origin change-branch`

Origin is your fork. The push output will include a URL where it pushed the branch. Paste the URL into your browser. You can review the changes and when ready press the "Create Pull Request" button. This creates the PR in the upstream repo. At this point developers (really anyone) can review the changes and create comments that recommend changes.

## Responding to review comments

You can discuss the proposed changes in the comments during review and make code changes in the source files and updte the PR as follows:

`Steps

      $ git add changed-files

      $ git commit --amend

      $ git push -f origin change-branch`

The "commit --amend" updates the existing commit instead of creating a new one. The "push -f" overwrites the existing branch in your fork. The push is immediately visible to all upstream reviewers. When reviewers agree with the changes a maintainer can press the "Merge" button which automatically merges the changes from your fork to upstream.

At this point you can delete the "change-branch" in your fork and in your local workspace. Everything is preserved upstream.

## Dealing with change conflicts

Occasionally a PR is merged that causes conflicts in your PR. You can resolve the changes as follows.

`Steps

      $ git remote update

      $ git rebase upstream/master`

The rebase may include changes that cannot be automatically resolved. When this happens edit the problem files and resolve the conflicts. Continue with the rebase.

`Steps

     $ git add edited-files

     $ git rebase --continue

     $ git push -f origin change-branch`



