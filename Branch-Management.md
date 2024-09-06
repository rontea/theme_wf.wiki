## Main branch

## Develop

> [!NOTE]
> Make sure that you are always in sync with the main branch. Regularly merge changes from `main` into `develop`. This keeps `develop` up to date with the latest stable code and ensures that any work done in `develop` is built on top of the latest changes in `main`.

#### Workflow to Sync Develop with Main:

- **Ensure main is up to date**: Before syncing develop with main, make sure you have the latest changes from main.
- **Merge main into develop**: Once main is updated, merge it into develop to bring all new changes into the development branch.
- **Resolve conflicts**: If there are conflicts during the merge, resolve them before committing.
- **Test the code**: After merging, ensure everything works properly in develop before continuing development.
##### Sync Develop with Main Steps:
  ```bash
  # Step 1: Switch to the 'main' branch
  git checkout main

  # Step 2: Pull the latest changes from the remote repository
  git pull origin main

  # Step 3: Switch to the 'develop' branch
  git checkout develop

  # Step 4: Merge 'main' into 'develop'
  git merge main

# Step 5: Resolve any merge conflicts if necessary

# Step 6: Push the updated 'develop' branch to the remote repository
git push origin develop

  ```


The **Develop** branch is the main branch for ongoing development. Features are developed in separate branches and merged into `develop` after they are completed and tested.

#### Develop Workflow:
1. **Create a feature branch from `develop`**: All new features should branch off from `develop`.
2. **Develop and test**: Perform development work in the feature branch, ensuring that it is fully tested.
3. **Merge back into `develop`**: Once the feature is complete and tested, merge it back into the `develop` branch.

#### Develop Steps
```bash
# Ensure your 'develop' branch is up to date
git checkout develop
git pull origin develop

# Create a new feature branch from 'develop'
git checkout -b feature/new-feature

# Apply your development changes, bug fixes, or new features

# Stage and commit your changes
git add .
npx git-cz  # Commitizen for standardized commit messages

# Push the feature branch to GitHub
git push origin feature/new-feature
```

#### Merging Back into `Develop`:
```bash
# Switch back to 'develop'
git checkout develop
git pull origin develop

# Merge your feature branch into 'develop'
git merge feature/new-feature

# Push the updated 'develop' branch to GitHub
git push origin develop
```

> [!IMPORTANT]
> **Always keep** `develop` up to date: Regularly pull the latest changes from `develop` to avoid conflicts.
> **Feature branches**: All new work should be done in a feature branch and merged into `develop` once complete.
> **Stable codebase**: Ensure all code merged into `develop` is stable and has been tested.

## Feature

## Alpha 

In the **Alpha** stage, we move the current `develop` branch into `alpha` for testing. This branch is dedicated to testing and bug fixing before progressing further in the workflow.

#### Workflow:
1. **Create an `alpha` branch from `develop`**: The `alpha` branch is created from the latest state of `develop` for testing purposes.
2. **Testing and Bug Fixes**: All tests and bug fixes should happen within the `alpha` branch.
3. **Move forward after successful testing**: Once testing is complete and no bugs remain, the `alpha` branch will be merged into the next stage (usually `beta` or back into `develop`).

#### Steps:

```bash
# Ensure your 'develop' branch is up to date
git checkout develop
git pull origin develop

# Create an 'alpha' branch from 'develop'
git checkout -b alpha/new-feature

# Apply necessary bug fixes or testing adjustments
  # Bug fixes - create a separate branch for fixing bugs found in alpha
  git checkout -b alpha/new-feature/bug
  
  # After bug fixes, switch back to the alpha feature branch
  git checkout alpha/new-feature

  # Merge the bug fix branch into the alpha feature branch
  git merge alpha/new-feature/bug
  
  # Delete alpha/new-feature/bug

# Stage and commit your changes

git add .
npx git-cz  # Commitizen for standardized commit messages

# Push the 'alpha' branch to GitHub
git push origin alpha/new-feature
```
- Bug fixes should stay in the alpha branch during testing.
- Once testing is complete, merge alpha into beta (or develop), not back into feature.
  ```bash
  # After testing is complete, merge alpha into develop
  git checkout develop
  git pull origin develop
  git merge alpha/new-feature

  # Push the updated develop branch
  git push origin develop
  ```

## Beta



