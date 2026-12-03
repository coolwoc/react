# 00 - Modernization plan

Goal: move the project to React 19 with the latest dependencies.
Branch: `feat-modernization`. One commit per step; merge to `main` when all steps are done.
Each step gets its own numbered file in this folder, written as the step is completed.

## Decisions

| Topic | Decision |
| --- | --- |
| Build tool | Vite 7 (replaces deprecated Create React App) |
| React | 19 (`createRoot`) |
| UI | MUI v7 (`@mui/material`, Emotion) |
| State | Redux Toolkit + react-redux 9 hooks |
| i18n | i18next 25, react-i18next 16 |
| Tests | Vitest + Testing Library |
| Lint / format | ESLint 9 (flat config), Prettier 3 |
| Node | >= 20.19 (Node 24 installed) |
| TanStack Query | Not added now: the app makes no API calls. Revisit when server data is needed. |

## Steps

| # | Step | Doc |
| --- | --- | --- |
| 01 | Baseline analysis | `01-baseline.md` |
| 02 | Replace CRA with Vite, `sass` instead of `node-sass`, TypeScript 5 | `02-vite.md` |
| 03 | Upgrade to React 19 (`createRoot`, new types) | `03-react-19.md` |
| 04 | Migrate MUI v4 to v7 (`makeStyles` to `sx`) | `04-mui-v7.md` |
| 05 | Migrate Redux to Redux Toolkit (slice, `configureStore`, hooks) | `05-redux-toolkit.md` |
| 06 | Upgrade i18next / react-i18next, disable debug | `06-i18n.md` |
| 07 | Remove unused dependencies and boilerplate (`web-vitals`, `moment`, `axios`, `classnames`) | `07-cleanup.md` |
| 08 | Replace Jest with Vitest, write real tests | `08-testing.md` |
| 09 | ESLint 9, Prettier 3, scripts | `09-lint-format.md` |
| 10 | Rewrite README, final verification (build, test, lint) | `10-final.md` |

## Verification after each step

`npm run typecheck`, `npm run lint`, `npm test`, `npm run build` (as each becomes available).

## Open items

- Pushing needs GitHub credentials (`gh auth login`); commits stay local until then.
