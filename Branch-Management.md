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

The **Feature** branch workflow is used for working on individual features or tasks before merging them back into the `develop` branch. Each new feature or bug fix should be developed in its own feature branch, which is then merged into `develop` once the feature is complete and tested.

### Workflow Overview:

1. **Create a new feature branch from `develop`**: All feature development should branch off from `develop`.
2. **Develop and test your feature**: Perform development work in the feature branch.
3. **Regularly pull updates from `develop`**: Keep your feature branch in sync with `develop` to avoid conflicts.
4. **Merge the feature back into `develop`**: After the feature is completed and tested, merge it back into `develop`.
5. **Clean up the feature branch**: Once merged, the feature branch can be deleted.

---

#### Steps for Working with Feature Branches

###### Step 1: Create a New Feature Branch

Before you start developing a new feature, create a new branch from `develop`.

```bash
# Ensure your 'develop' branch is up to date
git checkout develop
git pull origin develop

# Create a new feature branch
git checkout -b feature/my-new-feature
```

##### Step 2: `Develop` and Test

Make changes to your code, implement the feature, and test it thoroughly within this branch.

```bash
# Make your changes
# Stage and commit your changes
git add .
npx git-cz  # Use Commitizen to standardize commit messages

# Push your feature branch to the remote repository
git push origin feature/my-new-feature
```
##### Step 3: Keep Your `Feature` Branch in Sync with `Develop`

While developing, regularly pull the latest changes from `develop` to keep your feature branch up to date and avoid conflicts later.

```bash
# Pull the latest changes from 'develop' and merge into your feature branch
git pull origin develop

# Resolve any conflicts and commit changes
git add .
npx git-cz

```
##### Step 4: Merge Feature Branch into `Develop`

Once the feature is fully developed and tested, it’s time to merge it back into `develop`.

```bash
# Switch back to the 'develop' branch
git checkout develop
git pull origin develop

# Merge your feature branch into 'develop'
git merge feature/my-new-feature

# Push the updated 'develop' branch to the remote repository
git push origin develop
```
##### Step 5: Clean Up the Feature Branch
After successfully merging the feature into `develop`, you can delete the feature branch locally and remotely to keep the repository clean.

```bash
# Delete the feature branch locally
git branch -d feature/my-new-feature

# Delete the feature branch from the remote repository
git push origin --delete feature/my-new-feature
```
## Feature Testing Branch Workflow

The **Feature Testing Branch** is used to test a feature before merging it into `develop`. It is a branch created from the feature branch, allowing isolated testing without affecting the main `develop` branch. This helps catch bugs or issues before the feature is finalized.

### Workflow Overview:

1. **Create a feature testing branch from the feature branch**: This branch is created specifically for testing a new feature.
2. **Test the feature**: Perform tests, fix bugs, and ensure the feature is stable.
3. **Merge back into the feature branch**: Once testing is complete, merge any fixes back into the original feature branch.
4. **Continue the standard feature workflow**: After testing, follow the normal process to merge the feature back into `develop`.

#### Steps for Working with Feature Testing Branches

##### Step 1: Create a New Feature Testing Branch

After developing a `feature`, create a new testing branch from your `feature` branch to start testing the `feature`.

```bash
# Ensure you're on the feature branch and it is up to date
git checkout feature/my-new-feature
git pull origin feature/my-new-feature

# Create a new feature testing branch from the feature branch
git checkout -b feature/test-my-new-feature
```

##### Step 2: Perform Testing

Run tests, identify bugs, and make necessary fixes in the `feature` testing branch. Once the testing is complete and any bugs have been resolved, commit and push the changes.

```
# Make changes or bug fixes
# Stage and commit changes
git add .
npx git-cz  # Use Commitizen for standardized commit messages

# Push the feature testing branch to the remote repository
git push origin feature/test-my-new-feature
```
##### Step 3: Merge `Feature` Testing Branch Back into `Feature`
Once the `feature` testing is complete and all issues have been resolved, merge the `feature` testing branch back into the original `feature` branch.

```bash
# Switch back to the feature branch
git checkout feature/my-new-feature
git pull origin feature/my-new-feature

# Merge the testing branch into the feature branch
git merge feature/test-my-new-feature

# Push the updated feature branch to the remote repository
git push origin feature/my-new-feature
```

##### Step 4: Continue the `Feature` Workflow

After merging the testing branch into the feature branch, continue the normal feature workflow, including merging the feature into `develop` after testing is complete.

```bash
# Switch to 'develop' branch
git checkout develop
git pull origin develop

# Merge the feature branch into 'develop'
git merge feature/my-new-feature

# Push the updated 'develop' branch to the remote repository
git push origin develop
```
##### Step 5: Clean Up the `Feature` Testing Branch

After merging the `feature` testing branch into the `feature` branch, delete the `feature` testing branch to keep the repository clean.

```bash
# Delete the feature testing branch locally
git branch -d feature/test-my-new-feature

# Delete the feature testing branch from the remote repository
git push origin --delete feature/test-my-new-feature
```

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



