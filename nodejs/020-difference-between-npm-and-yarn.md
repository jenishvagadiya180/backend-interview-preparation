# 20. Difference between npm and Yarn

npm and Yarn are both JavaScript package managers. npm is commonly bundled with Node.js and records resolved dependencies in `package-lock.json`. Yarn is installed or enabled separately and uses `yarn.lock`. They support dependency management, scripts, workspaces and reproducible installations. Commands differ: `npm install express` versus `yarn add express`, and `npm uninstall express` versus `yarn remove express`. Modern Yarn offers features such as Plug'n'Play, depending on configuration. Neither package manager is universally faster; results depend on version, cache, project and settings. Choose the tool your team uses and avoid mixing lock files in one project.

## Example

npm: `npm ci`; modern Yarn: `yarn install --immutable` for lockfile-based installation.
