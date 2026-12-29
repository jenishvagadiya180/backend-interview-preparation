# 35. What is the purpose of package-lock.json?

`package-lock.json` records the resolved dependency tree, including exact package versions, integrity metadata and transitive dependencies. Even when package.json declares a range such as `^5.0.0`, the lock file records the resolved version used for installation. This improves reproducibility across developers, testing and deployments. `npm install` can update the lock file when dependencies change, while `npm ci` requires package.json and the lock file to agree and installs a clean dependency tree without updating it. Commit both files to Git for application projects. Lock files also help dependency auditing, although operating-system-specific optional packages may vary.

## Example

```bash
npm ci
npm test
```
