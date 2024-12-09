# **Main branch protection**
1. Main branch is read-only. Users cannot push to the branch.
2. Require a pull request before merging (When enabled, all commits must be made to a non-protected branch and submitted via a pull request before they can be merged into a branch that matches this rule.)
3. Require approvals(When enabled, pull requests targeting a matching branch require a number of approvals and no changes requested before they can be merged.)


# Project
1. All the progressed feature should be noted in project


# Branch
1. The development of each collaborator should be processed in `**feature branch**`
2. It is recommended to create '**feature branch**' in '**issue**' based on '**develop branch**'


# PR Rules
1. The commits from feature branch should be merged through '**Pull Request.**'
2. For merging the PR, At least 2 collborator's approve needed
3. Merge flow '**[feature -> develop -> main]**'
4. '**Pull requests**' - '**New pull requests**' - '**Set base, compare at the top left corner**' - '**Click create pull request button**'


# Conflict
1. If the confilct occurs because of the changes in develop branch, '**pull**' the '**develop branch**' to '**local**' and '**merge**' it to your '**feature branch**' for resolve the conflict. and then push the feature branch again

```
git pull origin develop
git switch feature
git merge develop

//fix the and commit result.

git push
```
