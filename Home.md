# Build under debian

`git checkout -t origin/debian`

`git checkout -- . && git clean -fdx && gbp buildpackage --git-upstream-tree=upstream/0.1.3 --git-debian-branch=debian --git-no-pristine-tar --git-force-create -uc -us`
