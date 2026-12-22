# 📝 Git Commit Convention

This document defines the **commit message convention** used in the
`authstack-client` project. It helps keep commit history clear and consistent.

Commitlint enforces these rules through a Husky `commit-msg` hook. A Husky
`pre-commit` hook runs ESLint and Prettier on staged JavaScript and JSX files.

---

## 🧩 Commit Message Format

Each commit should follow this format:

```text
type(scope): [emoji] message header

- body line 1
- body line 2

- footer line 1
- footer line 2
```

---

## 🧠 Formatting Rules

### Header

- Use lowercase letters (uppercase is allowed in filenames such as `README.md`
  and `App.jsx`)
- Do not end the header with a full stop
- Keep the header to **50 characters or fewer**
- An emoji is recommended; omitting it triggers a warning, not an error

### Body & Footer (optional)

- Use lowercase letters (uppercase is allowed in filenames)
- Put each point on a new line
- Do not end lines with a full stop
- Keep each line to **72 characters or fewer**

### General Rule

- Put one space after the colon (`:`); omitting it triggers a warning

---

## ✅ Validation Rules

- ❌ **Error** if the type is invalid
- ❌ **Error** if the header exceeds 50 characters
- ❌ **Error** if a body or footer line exceeds 72 characters
- ❌ **Error** if a header, subject, or body line ends with a full stop
- ❌ **Error** if the subject is empty or uppercase text is used outside filenames
- ⚠️ **Warning** if the scope is missing
- ⚠️ **Warning** if there is no space after the colon
- ⚠️ **Warning** if the header has no emoji

---

## 🔖 Types

| Commit Type | Title                    | Description                                                | Emoji |
| ----------- | ------------------------ | ---------------------------------------------------------- | :---: |
| `feat`      | Features                 | A new frontend feature                                     |  ✨   |
| `fix`       | Bug Fixes                | A bug fix                                                  |  🐛   |
| `docs`      | Documentation            | Documentation-only changes                                 |  📚   |
| `style`     | Styles                   | Formatting or styling changes without behavior changes     |  💎   |
| `refactor`  | Code Refactoring         | A code change that adds no feature and fixes no bug         |  📦   |
| `perf`      | Performance Improvements | A code change that improves performance                    |  🚀   |
| `test`      | Tests                    | Adding or correcting tests                                 |  🚨   |
| `build`     | Builds                   | Build system or dependency changes                        |  🛠   |
| `ci`        | Continuous Integration   | CI configuration or script changes                         |  ⚙️   |
| `chore`     | Chores                   | Other changes outside source or test code                  |  ♻️   |
| `revert`    | Reverts                  | Reverting a previous commit                                |  🗑   |

---

## 🎯 Recommended Scopes (Client)

> **Custom scopes are welcome** whenever a change applies to a specialized
> module or feature.

| Commit Scope | Description                              | Example                                        |
| :----------- | :--------------------------------------- | :--------------------------------------------- |
| `auth`       | Authentication screens and flows        | `feat(auth): ✨ add password reset form`       |
| `ui`         | Shared components, layout, and styling  | `style(ui): 💎 refine button spacing`          |
| `api`        | Backend API integration                 | `feat(api): ✨ add session refresh request`   |
| `config`     | Vite, ESLint, Prettier, and app settings| `chore(config): ♻️ configure vite aliases`    |
| `deps`       | Package installation or upgrades        | `build(deps): 🛠 add react router`             |

---

## 📝 Commit Message Examples

### Header Only

```text
feat(auth): ✨ add password reset form
```

```text
fix(api): 🐛 handle expired access token
```

```text
docs(config): 📚 document local setup
```

### Full Commit with Body

```text
feat(auth): ✨ add password reset form

- add email and verification code fields
- show validation errors beside each field
- connect the form to the password reset endpoint
```

### Full Commit with Header, Body, and Footer

```text
feat(auth): ✨ add session refresh handling

- retry protected requests after token refresh
- clear local session when refresh fails

- closes #42
- requires the backend refresh endpoint
```
