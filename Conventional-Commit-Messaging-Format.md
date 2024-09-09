Commitizen bumps versions based on specific commit types (e.g., feat, fix, etc.). To avoid generating unnecessary releases during branch development, adhere to the proposed conventional commit messaging structure.

```bash
git commit -m "type(scope): description"
```
## Type
These describe the kind of change you're making:

- **new**: Introducing a new feature or functionality.
- **update**: Enhancing or improving existing code without breaking backward compatibility.
- **fix**: Fixing a bug or issue in the application.
- **remove**: Removing or deprecating code, files, or features.
- **refactor**: Restructuring or cleaning up code without changing its behavior.
- **test**: Adding or updating tests.
- **docs**: Documentation updates.
- **chore**: Routine tasks that don't modify application behavior (e.g., dependency updates, build changes).
- **style**: Code styling changes (formatting, indentation, etc.).
- **perf**: Performance improvements.
- **ci**: Continuous integration or build system changes.

## Scope
These specify the area of the codebase affected. Use whatever is appropriate for your project:

- **new**: Introducing a new feature or functionality.
- **update**: Enhancing or improving existing code without breaking backward compatibility.
- **fix**: Fixing a bug or issue in the application.
- **remove**: Removing or deprecating code, files, or features.
- **refactor**: Restructuring or cleaning up code without changing its behavior.
- **test**: Adding or updating tests.
- **docs**: Documentation updates.
- **chore**: Routine tasks that don't modify application behavior (e.g., dependency updates, build changes).
- **style**: Code styling changes (formatting, indentation, etc.).
- **perf**: Performance improvements.
- **ci**: Continuous integration or build system changes.
- **frontend**: For changes to the UI or client-side code.
- **backend**: For changes in server-side logic or database interactions.
- **api**: Changes or additions to API endpoints.
- **auth**: Authentication-related changes.
- **db**: Database-related changes (migrations, schema updates).
- **ui**: Changes in the user interface (can be part of frontend).
- **deps**: Dependency-related changes, e.g., updating libraries or packages.
- **config**: Configuration changes.
- **tests**: Test-related changes or improvements.
- **docs**: Documentation-related changes.

## Guidelines for Writing Descriptions

The description should provide a brief and clear explanation of what has been done. Follow these guidelines:

### Be concise but informative:
- Describe the change in a simple and straightforward way.
- Avoid unnecessary details that don't add value to the commit.

### Use imperative mood:
- Write the message as if you are commanding the change, e.g., "Add", "Fix", "Remove", not "Added", "Fixed", or "Removed".
- Example: `new(frontend): implement user profile page` instead of `Added user profile page`.

### Focus on what and why, not how:
- Explain what was changed and why it was done. Details on how it was done belong in the code review or documentation.
- Example: `fix(backend): resolve user login failure when token expires` focuses on the issue resolved, not the specific method used to fix it.

### Stay relevant to the scope:
- Keep the description relevant to the scope. If you're working in multiple scopes, you might want to split the commit.

### Avoid overly technical jargon:
- Make sure your description is understandable by someone unfamiliar with the specific code changes but familiar with the project.





