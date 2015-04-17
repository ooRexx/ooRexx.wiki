How mirroring to Github works:

1. Create git repo using git-svn:
`git svn init -t releases -b branches -T trunk https://svn.code.sf.net/p/oorexx/code-0/main/`
1. Edit `.git/config` as follows:

     [svn-remote "svn"]
             url = https://svn.code.sf.net/p/oorexx/code-0
             fetch = main/trunk:refs/remotes/svn/trunk
             branches = main/branches/*:refs/remotes/svn/*
             tags = main/releases/*:refs/remotes/svn/tags/*

1. Run `git svn fetch`
1. Run `git remote add origin git@github.com:ooRexx/ooRexx.git`
1. Run `git for-each-ref --format='%(refname)' refs/remotes | while read ref; do git update-ref -d "$ref"; done`
1. Run `git gc`
