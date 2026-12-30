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
│   ├── 01_Basics/
│   ├── 02_first_tests/
│   ├── 03_Locators_Commands/
│   ├── 04_Session_Storage/
│   ├── 05_Allure_Reporting/
│   ├── 06_Multiple_Elements/
│   ├── 07_WebTables/              # screenshots/
│   ├── 08_Web_Select_Frames_Iframe/
│   ├── 09_Frame_Iframe/
│   ├── 10_Keyboard_Hover_Drag_Drop/
│   ├── 11_JS_Alerts/
│   ├── 12_Handle_SVG/
│   ├── 13_Shadow_DOM/
│   ├── 14_FileUpload/
│   ├── 15_File_Download/
│   ├── 16_Scroll_toElement/
│   ├── 17_Expect_Assertions/
│   ├── 18_Test_hooks/
│   ├── 19_Data_Driven_Testing/
│   ├── 20_Page_Object_Model/      # pages/
│   ├── 21_Fixture/                # fixtures/, pages/
│   ├── 22_Misc_Concepts/
│   ├── 23_Advance_Framework/
│   ├── Projects/
│   ├── rough/                     # BrowserContextOptions/, Referer/
│   └── example.spec.ts            # Sample tests
├── playwright.config.ts   # Playwright configuration
├── package.json           # Dependencies
├── package-lock.json      # Locked dependency versions
└── .gitignore             # Files excluded from Git
```

Empty folders hold a `.gitkeep` file so that Git tracks them. You can delete it once a folder has other files.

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
