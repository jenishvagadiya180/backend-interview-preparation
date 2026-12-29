# 150. How do you implement continuous integration for Node.js apps?

Continuous integration automatically validates changes when commits are pushed or pull requests are opened. Configure a CI tool such as GitHub Actions to check out code, install the project's supported Node version, run `npm ci` for reproducible dependencies, lint the code, run automated unit and integration tests, and build the application. Use an isolated test database or service containers when required. Configure required status checks to prevent merging failing changes, and store credentials in a secure CI secret store. CI validates changes, while continuous delivery or deployment automates releasing them. Keep workflow versions and runtime settings aligned with the project.

## Example

```yaml
name: Node.js CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm run build
```
