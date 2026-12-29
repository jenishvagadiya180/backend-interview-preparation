# 19. What is the role of Node Package Manager (npm)?

npm is the package manager commonly distributed with Node.js. It helps developers download reusable JavaScript packages from registries, manage project dependencies, execute scripts and publish libraries. `npm install express` adds Express to the project, while `npm install -D jest` adds a development dependency. `npm init -y` creates a default package.json, `npm run build` executes a configured script and `npm uninstall` removes a package. npm records resolved versions in package-lock.json. Use `npm ci` for clean reproducible installations in CI. Node executes JavaScript; npm manages the packages and project workflows used by that JavaScript application.

## Example

```bash
npm init -y
npm install express
npm install -D jest
npm test
```
