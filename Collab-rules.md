# **Main branch protection**
1. `Main branch` is `read-only.` Users `cannot push` directly to this branch.

2. `Pull Requests(PR)` are required for merging.

3. `Approvals Required.`



# **Project**
1. All progress and features should be recorded in the `Projcet section` to ensure tracking and collaboration.



# **Branch**
1. Each collaborator should work in a `feature branch.`
    * Example: `feature/login-page`, `feature/fix-navbar`

2. It is recommended to create `feature branch` in the `issue section`, and the branch should be based on the `develop branch.`



# **Commit**
1. Bug Fix
    |**keyWord**|**Meaning**|
    |-------------|-------------|
    | **FIX** | Indicates that the commits fixes a bug or an issues. |
2. Feature Implementation

3. Updates

4. Refactor

5. Documentation

6. Testing

7. Dependency Management

8. Reverting Changes.

9. Style and Formatting

10. Miscellaneous Keywords

# **Pull Request(PR) Rules**
1. All commits from a `feature branch` must be merged via a `Pull Request.`

2. All collaborators can review the changes in the `Files changed` tab of Pull Request section.

3. At least `two approvals` from collborators are required to merge a PR.

4. The merge flow should follow this sequence:
    '[feature -> develop -> main]'

5. Steps to create a Pull Requests:
    * Click `New Pull Request`.
    * Set `Base` and `Compare` at the top left forner.
    * Click the `Create Pull Request` button.



# **Conflict Resolution**
1. If the confilct occurs due to changes in `develop branch:`
    * Pull the lateds changes from the `develop branch` to your local repository.
    * Merge the `develop branch` into your `feature branch` to resolve conflict.
    * Push the updated `feature branch` again after resolving conflicts.

```
# Pull the latest changes from develop
git pull origin develop

# Switch to the feature branch
git switch feature

#Merge the develop branch into the feature branch
git merge develop

# Fix conflicts, then stage and commit the resolved files
git add .
git commit -m "RESOLVE conflict with develop branch"

# Push the updated feature branch
git push
```