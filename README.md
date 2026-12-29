# Playwright_Bhagya_Dec2026

End-to-end browser tests written with [Playwright](https://playwright.dev/) and TypeScript.

## Prerequisites

- [Node.js](https://nodejs.org/) (current LTS recommended)
- Git

## Setup

```bash
git clone https://github.com/Bhagya54/Playwright_Bhagya_Dec2026.git
cd Playwright_Bhagya_Dec2026
npm install
npx playwright install
```

`npm install` restores `node_modules/`, which is not stored in the repository. `npx playwright install` downloads the browsers.

## Running tests

| Command | What it does |
| --- | --- |
| `npx playwright test` | Run all tests in all browsers |
| `npx playwright test --project=chromium` | Run in one browser |
| `npx playwright test tests/example.spec.ts` | Run one file |
| `npx playwright test --headed` | Show the browser while running |
| `npx playwright test --ui` | Open the interactive UI mode |
| `npx playwright test --debug` | Step through tests with the inspector |
| `npx playwright show-report` | Open the last HTML report |

## Project structure

```
.
├── tests/
│   └── example.spec.ts    # Sample tests
├── playwright.config.ts   # Playwright configuration
├── package.json           # Dependencies
├── package-lock.json      # Locked dependency versions
└── .gitignore             # Files excluded from Git
```

## Configuration

Set in [playwright.config.ts](playwright.config.ts):

- Test folder: `tests/`
- Browsers: Chromium, Firefox, WebKit
- Tests run fully in parallel
- Reporter: HTML
- Trace collected on the first retry
- On CI (`CI` environment variable set): 2 retries, 1 worker, and `test.only` fails the run

## Current tests

[tests/example.spec.ts](tests/example.spec.ts) checks the Playwright website:

- **has title**: the page title contains "Playwright"
- **get started link**: clicking "Get started" shows the Installation heading
