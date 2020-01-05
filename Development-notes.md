This describes a development process that works with this repo.

# Setup

Start with creating a fork by pressing the "Fork" button on the home page. This will create the fork in your account. Clone the fork in a local directory and set it up for development.

`       $ mkdir projects

       $ git clone https://github.com/XXXXXX/iptraf-ng

       $ cd iptraf-ng`

XXXXXX is replaced by your account name.

Add upstream and the PRs to the local workspace by editing the .git/config file:

`      $ cat .git/config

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

`      $ git remote update`

You will now have your fork and master in your workspace.
