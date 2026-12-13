# Rebasing onto Remote Preserves Upstream SHAs

When syncing diverged histories with `git rebase origin/<branch>`, Git keeps fetched remote commits untouched, preserving their original SHAs, and replays only unpushed local commits on top of them.

Because each replayed commit receives a new parent pointer, it gets a brand-new SHA. Since those local commits do not exist on the remote yet, the new SHAs cause no conflict and make `origin/<branch>` a direct ancestor, enabling a fast-forward `git push`.