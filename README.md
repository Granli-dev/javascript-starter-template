# JavaScript Project Template

A reusable JavaScript project template configured with development tools for maintaining clean and consistent code.

## Tooling

- ESLint - identifies problems and enforces code-quality rules.
- Prettier - automatically formats code consistently.
- Husky - manages Git hooks.
- lint-staged - runs formatting and linting only on staged files.

## Installation

npm install

## Commands

npm run lint
npm run lint:fix
npm run format
npm run format:check

## Git workflow

When committing changes, Husky runs lint-staged automatically.

lint-staged runs:

- ESLint and Prettier on staged JavaScript files.
- Prettier on staged JSON and Markdown files.

This helps prevent incorrectly formatted or problematic code from being committed.
