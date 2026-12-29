# 33. How do you create a Node.js package?

A Node package contains reusable code and package metadata. Create a directory and run `npm init -y` to generate package.json. Write the library code in an entry file and expose functions using CommonJS or ES Module exports. Configure the package name, version, description, entry point or exports, and dependencies. Add tests and documentation so users understand the public API. Test locally using npm pack or by installing the local directory in another project. If publishing publicly, choose an available package name and ensure the package does not include secrets or unnecessary files.

## Example

```bash
mkdir my-math-package
cd my-math-package
npm init -y
npm pack --dry-run
```
