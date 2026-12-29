# 34. How do you publish a Node.js package to npm?

First initialize the package with npm init and configure its unique name, version, entry point and dependencies. Write reusable exports, tests, documentation and an appropriate license. Run the tests and `npm pack --dry-run` to inspect the package contents; never publish credentials or private files. Authenticate with npm using `npm login` or a supported trusted publishing workflow, then publish using `npm publish`. Public scoped packages can require `--access public`. Each published package version must be unique, so increment the version for updates. Other developers can then install it with `npm install package-name`.

## Example

```bash
npm test
npm pack --dry-run
npm login
npm publish
```
