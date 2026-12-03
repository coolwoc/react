# 01 - Baseline (before modernization)

Snapshot of the repository at commit `3384b69` ("first commit").

## What the project is

A small Create React App starter written in TypeScript:

- Redux counter (increment, decrement, reset)
- Language switcher (`en`, `es`, `tr`) with i18next
- Material-UI v4 components, SCSS styles

## Stack

| Area | Before |
| --- | --- |
| Build | Create React App (`react-scripts` 4.0.3) |
| React | 17.0.2 (`ReactDOM.render`) |
| UI | `@material-ui/core` 4 (`makeStyles`) |
| State | `redux` 4 + `redux-thunk` + `connect` |
| i18n | i18next 20, react-i18next 11 |
| Styles | `node-sass` 6 (deprecated, native build) |
| Tests | Jest via CRA, one boilerplate test that fails |
| TypeScript | 4.3 |
| Lint/format | CRA eslint config, Prettier via `npx` |

## Problems found

- CRA is deprecated and incompatible with React 19.
- `@material-ui/core` v4 does not support React 19.
- `node-sass` is deprecated and fails to build on current Node versions.
- Unused dependencies: `moment`, `axios`, `classnames`, `web-vitals`, `i18next-parser` (as a runtime dependency).
- `App.test.tsx` looks for "learn react", which the app does not render.
- i18next runs with `debug: true`.
- README is the CRA default.
- `any` types in props and the reducer.

## Modernization steps

See the other files in this folder, numbered in order.
