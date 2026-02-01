# Node.js ESLint Configuration Assignment

This project demonstrates a basic Node.js environment configured with **ESLint** using the modern **ES Module** system.

## Project Overview
The goal of this assignment was to set up a linter to enforce specific coding standards:
* **Module System**: Configured via `"type": "module"` in `package.json`.
* **ESLint Configuration**: Uses `eslint.config.js` with `import` and `export default` syntax.
* **Rules Enforced**: 
    * Mandatory semicolons (`semi: "always"`).
    * Double quote enforcement (`quotes: "double"`).

## Terminal Output
When running the linter command `npx eslint myfile.js`, the following errors are correctly identified:

1:1   error  'console' is not defined      no-undef
  1:13  error  Strings must use doublequote  quotes
  1:21  error  Missing semicolon             semi

✖ 3 problems (3 errors, 0 warnings)
  2 errors and 0 warnings potentially fixable with the `--fix` option.
