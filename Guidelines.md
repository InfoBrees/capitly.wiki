---

title: Software Project Guidelines
author: Team
version: 1.0
description: Simple and consistent rules for naming, structure, and Git usage in a software project.
----------------------------------------------------------------------------------------------------

# Software Project Guidelines

A concise guide for keeping a project clean, consistent, and easy to work with.

[TOC]

---

## File and Folder Naming

### General Rules

* use consistent casing across the project
* avoid spaces (use `-` or `_`)
* keep names short and descriptive
* prefer lowercase unless required otherwise

### Conventions

| type       | convention | example           |
| ---------- | ---------- | ----------------- |
| files      | kebab-case | `user-service.ts` |
| config     | lowercase  | `dockerfile`      |
| classes    | PascalCase | `UserService.ts`  |
| components | PascalCase | `UserCard.jsx`    |
| constants  | UPPER_CASE | `API_URL`         |

### Folder Structure

* use plural names (`components/`, `services/`)
* group by feature, not by technical layer

example:

```
/features
  /auth
    login.ts
    register.ts
```

avoid:

```
/controllers
/services
/models
```

---

## Branch Naming

### Format

```
<type>/<short-description>
```

### Types

* `feature/` new features
* `fix/` bug fixes
* `hotfix/` urgent fixes
* `chore/` maintenance
* `docs/` documentation
* `refactor/` code improvements

### Examples

```
feature/user-auth
fix/login-error
refactor/auth-flow
```

optional:

```
feature/JIRA-123-user-auth
```

---

## Commit Messages

### Format

```
<type>: <short description>
```

### Examples

* `feat: add login endpoint`
* `fix: handle null pointer`
* `docs: update readme`

### Rules

* use present tense
* keep under ~72 characters
* add details in body if needed

---

## Project Structure

```
/src
  /features
  /shared
  /utils
/tests
/docs
```

### Guidelines

* separate business logic from infrastructure
* reuse code via `shared` or `utils`
* mirror structure in tests

---

## Testing

### File Naming

```
user-service.ts
user-service.test.ts
```

or:

```
/__tests__/user-service.test.ts
```

---

## Config and Environment

* use `.env` files
* never commit secrets
* provide `.env.example`

---

## Code Style

### Do

* use a formatter (prettier)
* use a linter (eslint)
* automate checks (pre-commit hooks)

### Don't

* mix different styles in one project
* skip formatting before commits

---

## Git Workflow

### Steps

1. create branch from `main`
2. implement changes
3. commit with clear messages
4. open pull request
5. review and merge

---

## Best Practices

### Do

* keep branches focused (one feature per branch)
* keep pull requests small
* write clear descriptions
* delete merged branches

### Don't

* mix unrelated changes
* create large, hard-to-review PRs

---

## Example

```
# Task

Implement user authentication.

# Requirements
- login endpoint
- validation
- error handling

# Output
- working API
- tests included
```
