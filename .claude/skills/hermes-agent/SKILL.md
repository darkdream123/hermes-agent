```markdown
# hermes-agent Development Patterns

> Auto-generated skill from repository analysis

## Overview
This skill teaches you the core development patterns and conventions used in the `hermes-agent` TypeScript codebase. You'll learn how to structure files, write imports and exports, follow commit message standards, and write tests in alignment with the repository's practices. This guide is ideal for contributors aiming for consistency and maintainability.

## Coding Conventions

### File Naming
- Use **kebab-case** for all file names.
  - Example: `hermes-agent-core.ts`, `message-handler.test.ts`

### Import Style
- Use **relative imports** for referencing local modules.
  - Example:
    ```typescript
    import { processMessage } from './message-processor';
    ```

### Export Style
- Use **named exports** instead of default exports.
  - Example:
    ```typescript
    // In message-processor.ts
    export function processMessage(msg: string) { ... }

    // In another file
    import { processMessage } from './message-processor';
    ```

### Commit Messages
- Follow **Conventional Commits** format.
- Common prefix: `chore`
- Example:
  ```
  chore: update dependencies to latest versions
  ```

## Workflows

_No automated workflows detected in this repository._

## Testing Patterns

- Test files follow the pattern: `*.test.*` (e.g., `message-handler.test.ts`)
- Testing framework is **unknown** (not detected), but tests are colocated with source files or in the same directory.
- Example test file structure:
  ```typescript
  // message-handler.test.ts
  import { handleMessage } from './message-handler';

  describe('handleMessage', () => {
    it('should process valid messages', () => {
      // test implementation
    });
  });
  ```

## Commands
| Command | Purpose |
|---------|---------|
| /conventions | Show coding conventions for this repo |
| /test-patterns | Show how to write and locate tests |
| /commit-guidelines | Show commit message standards |
```
