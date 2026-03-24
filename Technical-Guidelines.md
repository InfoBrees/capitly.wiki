# Technical Guidelines

A concise guide for keeping a project clean, consistent, and easy to work with.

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
| files      | camelCase | `userService.ts` |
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
<issuenr>-<type>-<short-description>
```

Creating branch through issue automatically generates name accepted by guidelines.

---

## Commit Messages

### Format

```
<type>(#<nr>): <short description>
```

### Examples

* `feat(#13): add login endpoint`
* `fix(#8): handle null pointer`
* `docs(#5): update readme`

### Rules

* use present tense
* add details in body if needed

---

## Pull Request (PRs)

### Format

```
<issue-type>(#<issue-nr>): <issue-title> 
``` 

### Examples

`feat: add login endpoint` - issue with number 13

to

`feat(#13): add login endpoint` - pull request

---

## Testing

### File Naming

```
userService.ts
userService.test.ts
```

or:

```
/__tests__/userService.test.ts
```

---

## Config and Environment

* use `.env` files
* never commit secrets
* provide `.env.example`

---

## Code Style

### Do

* use a formatter
* use a linter
* automate checks

### Don't

* mix different styles in one project
* skip formatting before commits

---

## Best Practices

### Do

* keep branches focused (one feature per branch)
* write clear descriptions
* delete merged branches

### Don't

* mix unrelated changes
