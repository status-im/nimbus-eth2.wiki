## Bumping all submodules to their latest HEADs

**Warning**: revert the submodules to their designated commits with `make update` before branching, committing and creating new PRs. Don't bump submodules if you don't need to. Don't blame Git submodules for any breakage. Don't expect any form of official support for this workflow.

From a nim-beacon-chain repo, after the usual `git pull; make update`, in a new branch:

```bash
# bump all submodules, temporarily:
make update-remote
# undo some bumps:
git submodule update --recursive vendor/go/src/github.com/libp2p/go-libp2p-daemon vendor/news
# test, commit, push branch, create PR as usual
```
