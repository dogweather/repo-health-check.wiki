There are multiple branching and tagging styles.

# Branches

## Feature branches
Created for developing testing new features without disrupting the development process.
The ultimate fate is to be merged or deleted.

If a feature branch goes stale, it probably indicates development process problems.

### How to detect
* Frequent build failures?
* All post-branch commits are new commits.

## Long-term support branches
Created to avoid introducing risky changes to stable releases.
The ultimate fate may be to get deleted eventually or to stay there for a very long time.

### How to detect
* Infrequent commits over a long period?
* Most commits are cherry-picked from other branches.

# Tags

What do you mean by "tags in use"? :)