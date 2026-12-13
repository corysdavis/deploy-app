Bug Summary – deploy-app

1. "Cannot find module '@testing-library/react'": installed @testing-library/react and @testing-library/dom.
2. "toBeInTheDocument is not a function": installed @testing-library/jest-dom and loaded it in a new src/setupTests.js.
3. git add staged thousands of node_modules files: added a .gitignore excluding node_modules, build and .env.

Debugged using Jest error output and the browser DevTools Console. All 4 tests pass.
Live app: https://corysdavis.github.io/deploy-app