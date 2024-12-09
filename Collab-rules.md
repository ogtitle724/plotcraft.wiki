# **Main branch protection**
1. `Main branch` is `read-only.` Users `cannot push` directly to this branch.

2. `Pull Requests(PR)` are required for merging.

3. `Approvals Required.`
<br><br><br><br>


# **Project**
1. All progress and features should be recorded in the `Projcet section` to ensure tracking and collaboration.
<br><br><br><br>


# **Branch**
1. Each collaborator should work in a `feature branch.`

    * Example: `feature/login-page`, `feature/fix-navbar`
<br><br>

2. It is recommended to create `feature branch` in the `issue section`, and the branch should be based on the `develop branch.`
<br><br><br><br>


# **Commit**
All commit messages must follow a structured format for clarity and consistency.
<br><br>

## **Commit Format**
```
KEYWORD: descriptive summary of the change
```

**Examples**
* `ADD: Login page functionality`
* `FIX: Resolve crash on user logout`
* `UPDATE: Improve error messages on registration form`
<br><br><br>

## **Commit Keywords**
1. **Bug Fixs**

    |  **Keyword**  | **Meaning**                                                                 |
    |---------------|-----------------------------------------------------------------------------|
    | **FIX**       | Indicates that the commit fixes a bug or an issue.                         |
    | **BUGFIX**    | Emphasizes the resolution of a specific bug.                               |
    | **PATCH**     | Refers to applying a small code change to fix a bug or problem.            |
    | **RESOLVE**   | Used when a bug or issue is resolved, often linked to an issue tracker.    |
<br>

2. **Feature Implementation**

    | **Keyword**   | **Meaning**                                                                 |
    |---------------|-----------------------------------------------------------------------------|
    | **ADD**       | Indicates new functionality, files, or features are added.                 |
    | **IMPLEMENT** | Specifies the addition or completion of a new feature.                     |
    | **INTRODUCE** | Introduces a new concept, feature, or framework in the codebase.           |
    | **CREATE**    | Highlights the creation of a new component, file, or feature.              |
<br>

3. **Updates**

    | **Keyword**   | **Meaning**                                                                 |
    |---------------|-----------------------------------------------------------------------------|
    | **UPDATE**    | Denotes changes or improvements to existing features or files.             |
    | **UPGRADE**   | Refers to upgrading dependencies, libraries, or frameworks.                |
    | **REFINE**    | Indicates minor improvements or optimizations in the code.                 |
    | **ENHANCE**   | Emphasizes performance or usability improvements.                          |
<br>

4. **Refactoring**

    | **Keyword**   | **Meaning**                                                                 |
    |---------------|-----------------------------------------------------------------------------|
    | **REFACTOR**  | Refers to restructuring the code without changing its behavior.            |
    | **CLEANUP**   | Focuses on removing unnecessary code or files.                             |
    | **RENAME**    | Indicates renaming files, variables, or functions.                         |
    | **MOVE**      | Refers to relocating files or code within the repository.                  |
<br>

5. **Documentation**

    | **Keyword**   | **Meaning**                                                                 |
    |---------------|-----------------------------------------------------------------------------|
    | **DOCS**      | Refers to changes in documentation.                                        |
    | **COMMENT**   | Adding or modifying comments in the code.                                  |
    | **EXAMPLE**   | Provides sample code or usage examples.                                    |
<br>

6. **Testing**

    | **Keyword**   | **Meaning**                                                                 |
    |---------------|-----------------------------------------------------------------------------|
    | **TEST**      | Adds or modifies test cases.                                               |
    | **COVERAGE**  | Indicates improvements in test coverage.                                   |
    | **MOCK**      | Refers to the creation or use of mock data for testing.                    |
<br>

7. **Dependency Management**

    | **Keyword**   | **Meaning**                                                                 |
    |---------------|-----------------------------------------------------------------------------|
    | **DEPENDENCY**| Adds or updates project dependencies.                                      |
    | **BUMP**      | Indicates version upgrades for dependencies.                              |
    | **INSTALL**   | Refers to adding a new dependency or library.                              |
<br>

8. **Reverting Changes**

    | **Keyword**   | **Meaning**                                                                 |
    |---------------|-----------------------------------------------------------------------------|
    | **REVERT**    | Reverts a previous commit or change.                                       |
    | **ROLLBACK**  | Alternative to `REVERT`, emphasizes undoing a larger change.               |
<br>

9. **Style and Formatting**

    | **Keyword**   | **Meaning**                                                                 |
    |---------------|-----------------------------------------------------------------------------|
    | **STYLE**     | Refers to code style changes (e.g., indentation, formatting).              |
    | **FORMAT**    | Focuses on reformatting code for consistency.                              |
<br>

10. **Miscellaneous Keywords**

    | **Keyword**   | **Meaning**                                                                 |
    |---------------|-----------------------------------------------------------------------------|
    | **REMOVE**    | Deletes files, code, or dependencies.                                      |
    | **DEPRECATE** | Marks a feature or method as deprecated.                                   |
    | **CONFIG**    | Refers to configuration changes.                                           |
<br><br><br><br>


# **Pull Request(PR) Rules**
1. All commits from a `feature branch` must be merged via a `Pull Request.`

2. All collaborators can review the changes in the `Files changed` tab of Pull Request section.

3. At least `two approvals` from collborators are required to merge a PR.

4. The merge flow should follow this sequence:
    * '[feature -> develop -> main]'

5. Steps to create a Pull Requests:
    * Click `New Pull Request`.
    * Set `Base` and `Compare` at the top left forner.
    * Click the `Create Pull Request` button.
<br><br><br><br>


# **Conflict Resolution**
1. If the confilct occurs due to changes in `develop branch:`

    * Pull the lateds changes from the `develop branch` to your local repository.
    * Merge the `develop branch` into your `feature branch` to resolve conflict.
    * Push the updated `feature branch` again after resolving conflicts.
<br>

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