# 26. How does Node.js resolve module paths?

Node resolves imports based on the specifier and module system. Built-in modules such as `node:fs` are available directly. Relative specifiers resolve from the importing module's directory. For bare package names, Node searches appropriate node_modules directories, moving towards parent directories as needed. Package metadata, especially `exports` and `main`, determines entry points and supported subpaths. CommonJS can try file extensions and directory entry points when resolving local modules, while ESM normally requires explicit relative file extensions. Failed resolution produces a module-not-found error. Use consistent import paths and explicit module settings to avoid confusing behavior.

## Example

`require.resolve('./user')` returns the filename that CommonJS would load.
