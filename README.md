# AuthStack Client

The React frontend for [AuthStack](https://github.com/abhijitsinha-dev/authstack-server), an authentication service with a separate backend API.

## Project status

This client is currently at the React and Vite starter stage. The authentication screens, API integration, and final styling system have not been implemented yet. Tailwind CSS and other UI libraries can be added as the frontend takes shape.

The backend already provides authentication and account-management APIs, including signup verification, login and token refresh, password reset, session management, and profile updates. These are backend capabilities; they are not yet available through this client.

## Tech stack

- React
- Vite
- JavaScript (ES modules)
- ESLint

## Getting started

Install a compatible version of Node.js and npm, then run these commands from the `client` directory:

```sh
npm install --save-dev @commitlint/cli@21.3.0 @commitlint/config-conventional@21.3.0 husky@9.1.7
npm run dev
```

Vite prints the local development URL in the terminal.

## Available scripts

| Command                | Description                                                         |
| ---------------------- | ------------------------------------------------------------------- |
| `npm run dev`          | Start the Vite development server.                                  |
| `npm run lint`         | Run ESLint on the client project.                                   |
| `npm run lint:cache`   | Run ESLint with caching enabled.                                    |
| `npm run lint:fix`     | Run ESLint and fix issues automatically.                            |
| `npm run format`       | Format the codebase with Prettier.                                  |
| `npm run format:check` | Check the codebase for formatting issues with Prettier.             |
| `npm run format:cache` | Check the codebase for formatting issues with Prettier and caching. |
| `npm run build`        | Create a production build in `dist/`.                               |
| `npm run preview`      | Preview the production build locally. Run `npm run build` first.    |

## Backend API

The backend repository contains the API implementation and modular OpenAPI specifications in `docs/api/`. Its README includes backend setup instructions. When the backend is running locally, the interactive API documentation is available at [http://localhost:5000/api-docs](http://localhost:5000/api-docs).

## Commit messages

Commits are checked with Commitlint and a Husky `commit-msg` hook. A `pre-commit` hook also runs ESLint and Prettier on staged JavaScript and JSX files. The first-install command above installs and configures the hooks. See the [commit convention](./docs/COMMIT_CONVENTION.md) for the required format and examples.

## License

This project is distributed under the ISC License. See [LICENSE](./LICENSE).
