**TODO**: many things to be added

## SCM workflow: when to open branches, when and how to merge

TODO


## Branches

Please, **talk to involved developers** before pushing a new branch on a repository. We should avoid the proliferation of many branches and tags, as well as confusing, untidy and unclear branch/tag names.

### Naming branches

* Please, **name new branches like this**: `YYYYMMDD-<specific-meaning>`.
* Use the year-to-day format, so that branches are easily sorted by `git` and other tools
* Omit the day or even the month, depending on how long time you expect to work on the branch.
* After the date prefix, **use a semantically-meaningful and specific name**, so that everyone knows what it's about, and everyone knows what's about even in weeks, months, years (including yourself)

**Good Examples**:

* 20220512-lucene-boost-experiment: probably I'll work on this for one or a couple of days at most
* 202308-spring-migration: maybe it will require am month or longer, day omitted
* 2021-java-9-migration: will require months and won't be done again in 2021, month and day omitted
* 20230731-table-sorting-fix-issue-27: branch related to a specific issue

**Bad examples**

* ui-gene-selector: prefix them with date markers
* 202308-changes: which changes? It's too generic, not clear at all what it means
* 202308-ui-changes: better, but still too generic
* 20220418-my-tmp-code-rev: if it's temp and yours, then **don't push it to github**.

## Merging branches into main

TODO


## "Closing" branches

Please, **do the following 'closing operations'** when you think the work on a given branch is concluded, at least for the time being (as you'll see, a branch can be re-opened if needed). 

In older versioning systems like SVN, it was possible to close a branch: ie, the branch was marked as 'closed' and no commit could be added to it until it was possibly re-opened.

This is useful to have a record of the repo evolution, to check what changes were introduced by eg, a feature branch, to keep the list of current branches short and possibly, to re-open an old branch.

Since doesn't allow for closing branches, this has to be emulated, as [it is explained here][BR10]

```bash
# Create a tag in the archive/ namespace, referring to the same commit of the branch to close 
# The same branch name is used, use always the same archive/ prefix
git tag "archive/2023-example-branch" "2023-example-branch"

# Delete the branch
git branch --delete 2023-example-branch

# Propagate everything from local to upstream (ie, github)
git push origin --delete "2023-example-branch"
git push --tags
```

This is **easy to do [with this script](git-archive-label.sh)**.

The same approach (and the linked script) can be used to archive tags too and clean up the tag list.

Please, **ensure you've merged the branch before closure** (with a 'formal' commit, see TODO).

Please, **do not leave too many branches opened for a long time**, please, **do not delete branches** when they aren't needed anymore, since keeping a historical record using the approach above is preferable and can be useful in future.

[BR10]: http://stackoverflow.com/questions/10242924)
