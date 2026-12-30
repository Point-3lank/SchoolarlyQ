# Contributing to SchoolarlyQ

Thank you for contributing to SchoolarlyQ. Contributions may include bug fixes, features, documentation, tests, accessibility improvements, and security reports.

## Before Contributing

- Read the repository documentation and existing code conventions.
- Search open issues and pull requests for duplicate work.
- Open an issue for substantial features or behavior changes before implementation.
- Do not submit copyrighted exam questions or other restricted content unless you have permission and the repository can lawfully host it.

## Development Setup

Requirements:

- Node.js 18 or newer
- npm or Yarn
- MongoDB

Install and run:

```bash
yarn
yarn dev
```

Create local environment variables based on the application's configuration without committing secrets.

## Making a Change

1. Create a focused branch.
2. Keep the change small and specific.
3. Follow existing Next.js, React, TypeScript, and Tailwind patterns.
4. Use repository, service, and action boundaries consistently.
5. Add or update tests for behavioral changes.
6. Run lint, typecheck, tests, and a production build when relevant.

Useful checks:

```bash
yarn lint
yarn typecheck
yarn test
yarn build
```

## Pull Requests

Include:

- A clear summary of the problem and solution
- The affected screens or code areas
- Test steps and test results
- Screenshots or recordings for user-interface changes
- Any environment variables or migration changes

Do not include API keys, passwords, database credentials, private student records, or unrelated changes.

## Commit Style

Use clear, imperative commit subjects, for example:

- `Fix quiz score retrieval`
- `Add exam filtering validation`
- `Document local setup`

## Security

Do not report security vulnerabilities through public issues. Follow [SECURITY.md](SECURITY.md).

## Legal Terms

By contributing, you confirm that:

- Your contribution is your original work or you have permission to submit it
- It does not knowingly violate another person's intellectual property or confidentiality obligations
- You license your contribution under the repository's MIT License

Maintainers may decline, revise, or remove contributions that do not meet project requirements.
