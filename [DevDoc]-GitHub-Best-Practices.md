**TODO**: many things to be added

## SCM workflow: when to open branches, when and how to merge

TODO


## Branches

Please, **talk to involved developers** before pushing a new branch on a repository. We should avoid the proliferation of many branches, as well as confusing, untidy branch names. Same for tags.

### Naming branches

* Please, **name new branches like this**: `YYYYMMDD-<specific-meaning>`.
* Use the year-to-day format, so that branches are easily sorted by `git` and other tools
* Omit the day or even the month, depending on how long time you expect to work on the branch.
* After the date prefix, **use a semantically-meaningful and specific name**, so that everyone knows what it's about, and everyone knows what's about even in weeks, months, years (including yourself)

**Good Examples**:

```
20220512-lucene-boost-experiment # Probably I'll work on this for one or a couple of days at most
202308-spring-migration # Maybe it will require am month or longer, day omitted
2021-java-9-migration # Will require months and won't be done again in 2021, month and day omitted
20230731-table-sorting-fix-issue-27 # Branch related to a specific issue
```

## Merging branches into main

TODO


## "Closing" branches

Please, **do the following 'closing operations'** when you think the work on a given branch is concluded, at least for the time being (as you'll see, a branch can be re-opened if needed). 

In older versioning systems like SVN, it was possible to close a branch: ie, the branch was marked as 'closed' and no commit could be added to it until it was possibly re-opened.

This is useful to have a record of the repo evolution, to check what changes were introduced by eg, a feature branch, to keep the list of current branches short and possibly, to re-open an old branch.


Please, **do not leave too many branches opened for a long time**, please, **do not delete branches** when no longer needed, since keeping a historical record via archive tags is preferable and can be useful in future.