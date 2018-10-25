# Handling a pull request with merge conflicts

In order to reduce the burden of work on the reviewer, a pull request should ideally be mergeable with the `master` branch with no conflicts.

If you create a pull request and GitHub indicates that there are merge conflicts then you should merge the `master` branch into your code branch before opening the pull request. That way, the review can fast-forward reviewed changes without conflict.

The process is as follows:

1. Add the original repository as a remote named “upstream”

    `git remote add upstream https://github.com/JonathanAndrews/acebook-RecipeBookBook`

2. Fetch the newest work from that remote

    `git fetch upstream`

3. Merge the main branch of that repository into your topic branch

    `git merge upstream/master`

4. Fix the conflict that occurred (e.g. fix conflicts in conflicted.file)

```
    vim conflicted.file
    git add conflicted.file
    git commit
```

5. Push back up to the same topic branch

    `git push origin feature-branch-name`
