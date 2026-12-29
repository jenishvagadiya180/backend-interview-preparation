# 18. Explain the role of the package.json file

`package.json` is the primary package metadata and configuration file for a Node.js project. It describes the package's name, version, dependencies, development dependencies, scripts and module configuration. `dependencies` lists packages needed at runtime, while `devDependencies` contains development and testing tools. `scripts` defines repeatable commands such as start, build and test. `type` influences how `.js` files are interpreted; `main` and `exports` can define package entry points. npm uses this file when installing packages and executing scripts. Commit it with the lock file so teammates and deployment pipelines can install a consistent project setup.

## Example

```json
{"name":"my-api","version":"1.0.0","scripts":{"start":"node app.js"},"dependencies":{"express":"^5.0.0"}}
```
