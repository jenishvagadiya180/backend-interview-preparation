# 27. Difference between local and global modules

Local packages are installed for a particular project, usually inside its node_modules folder. They are declared in package.json, allowing each project to control versions and reproduce its environment. A developer may also call their own files local modules. Global npm packages are installed using `npm install -g` and are primarily intended for command-line tools available through the configured PATH. Installing a library globally does not normally make it available to regular module imports. Keep runtime dependencies and most development tools local so teammates and CI use the same versions.

## Example

```bash
npm install express
npm install -D nodemon
npm install -g pm2
```
