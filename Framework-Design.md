# Playwright + JavaScript E2E Framework — Action Steps 

---

## **1. Pre-requisites**

```bash
node -v
npm -v
git --version
```

* Install Node.js (LTS), npm, Git, VS Code, optional nvm.

---

## **2. Project Initialization**

```bash
mkdir e2e-playwright
cd e2e-playwright
npm init -y
npm install -D @playwright/test
npx playwright install
```

`package.json`:

```json
{
  "type": "module",
  "scripts": {
    "test": "npx playwright test",
    "test:headed": "npx playwright test --headed",
    "test:debug": "npx playwright test --project=chromium --headed --trace on",
    "show-report": "npx playwright show-report"
  }
}
```

---

## **3. Project Structure**

```
e2e-playwright/
├─ tests/
├─ pages/
├─ utils/
├─ playwright.config.js
├─ package.json
├─ .env
└─ .github/workflows/
```

---

## **4. Playwright Config (`playwright.config.js`)**

```js
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  timeout: 30000,
  retries: process.env.CI ? 2 : 0,
  outputDir: 'test-results/',
  reporter: [
    ['list'],
    ['html', { open: 'never', outputFolder: 'playwright-report' }],
    ['junit', { outputFile: 'test-results/results.xml' }]
  ],
  use: {
    headless: true,
    baseURL: process.env.BASE_URL || 'http://localhost:3000',
    viewport: { width: 1280, height: 720 },
    actionTimeout: 10000,
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    trace: 'on-first-retry'
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox',  use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit',   use: { ...devices['Desktop Safari'] } }
  ]
});
```

---

## **5. Page Object Model (POM)**

**`pages/BasePage.js`**

```js
export class BasePage {
  constructor(page) { this.page = page; }
  async navigateTo(path) { await this.page.goto(path); }
  async click(locator) { await locator.click(); }
  async fill(locator, text) { await locator.fill(text); }
}
```

**`pages/LoginPage.js`**

```js
import { BasePage } from './BasePage.js';
export class LoginPage extends BasePage {
  constructor(page) {
    super(page);
    this.usernameInput = page.locator('#username');
    this.passwordInput = page.locator('#password');
    this.loginButton = page.locator('button[type="submit"]');
  }
  async goto() { await this.navigateTo('/login'); }
  async login(username, password) {
    await this.fill(this.usernameInput, username);
    await this.fill(this.passwordInput, password);
    await this.click(this.loginButton);
  }
}
```

**`tests/login.spec.js`**

```js
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage.js';
import { users } from '../utils/testData.js';

test.describe('Login Tests', () => {
  test('user can login successfully', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(users.validUser.username, users.validUser.password);
    await expect(page).toHaveURL('/dashboard');
  });

  test('login fails with invalid credentials', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login(users.invalidUser.username, users.invalidUser.password);
    await expect(page.locator('.error')).toHaveText('Invalid username or password');
  });
});
```

**`utils/testData.js`**

```js
export const users = {
  validUser: { username: 'alice', password: 'Password123' },
  invalidUser: { username: 'bob', password: 'WrongPass' }
};
```

---

## **6. Running Tests**

```bash
npx playwright test
npx playwright test tests/login.spec.js
npx playwright test -g "user can login successfully"
npx playwright test --project=chromium
npx playwright test --headed
npx playwright test --headed --trace on
npx playwright show-report
```

---

## **7. GitHub Actions Workflow**

**`.github/workflows/playwright.yml`**

```yaml
name: Playwright E2E Tests
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 60
    strategy:
      matrix:
        browser: [chromium, firefox, webkit]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 18
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx playwright test --project=${{ matrix.browser }} --reporter=list,github
      - uses: actions/upload-artifact@v3
        with:
          name: playwright-report
          path: playwright-report
      - uses: actions/upload-artifact@v3
        with:
          name: test-artifacts
          path: test-results/
```

---

## **8. Environment Variables**

**`.env`**

```
BASE_URL=https://staging.example.com
USERNAME=alice
PASSWORD=Password123
```

**Load in config/tests**

```js
import dotenv from 'dotenv';
dotenv.config();
```

---

## **9. Utilities**

**`utils/helpers.js`**

```js
export async function waitForNetworkIdle(page, timeout = 5000) {
  await page.waitForLoadState('networkidle', { timeout });
}
```

---

## **10. Screenshots, Video, Trace**

Configured in `playwright.config.js` under `use`:

```js
screenshot: 'only-on-failure',
video: 'retain-on-failure',
trace: 'on-first-retry'
```

**Manual screenshot**

```js
await page.screenshot({ path: 'screenshots/homepage.png', fullPage: true });
```

**Open trace**

```bash
npx playwright show-trace test-results/<trace-folder>/trace.zip
```

---

## **11. Debugging Commands**

```bash
npx playwright test --headed
await page.pause();
npx playwright show-trace trace.zip
page.on('console', msg => console.log(msg.text()));
```

---

## **12. Folder Summary**

```
e2e-playwright/
├─ tests/
│  ├─ login.spec.js
├─ pages/
│  ├─ BasePage.js
│  └─ LoginPage.js
├─ utils/
│  ├─ helpers.js
│  └─ testData.js
├─ playwright.config.js
├─ package.json
├─ .env
└─ .github/workflows/
   └─ playwright.yml
```



---

## **1. Overview of Playwright**

* Playwright is an **end-to-end automation framework** for web applications.
* Supports **all modern browsers**: Chromium, Firefox, WebKit.
* Offers **cross-platform testing** (Windows, macOS, Linux).
* Provides **built-in features**: automatic waits, screenshots, video recording, tracing, multiple contexts, and network interception.

**Key advantage:** It eliminates most flakiness associated with browser automation compared to Selenium.

---

## **2. ES Modules (`import/export`)**

* Modern JavaScript standard for modular code.
* Allows **clear separation of concerns** between tests, page objects, and utilities.
* Improves maintainability and readability in large projects.
* Example:

```js
import { LoginPage } from './pages/LoginPage.js';
```

---

## **3. Page Object Model (POM)**

* **Design pattern** used for organizing web automation code.
* Separates **page structure** (selectors) and **actions** from **test assertions**.

**Benefits:**

1. Single source of truth for locators.
2. Easy to update tests when the UI changes.
3. Promotes reusable and readable code.
4. Reduces duplication in test scripts.

**Example Flow:**

```
Test -> Page Object -> Locator -> Action -> Browser
```

---

## **4. Test Structure**

* Tests should be **independent** and **idempotent**.
* Use `test.describe` to group related tests.
* Use hooks:

  * `test.beforeAll` → runs once before all tests in a file.
  * `test.beforeEach` → runs before every test.
  * `test.afterEach` → runs after every test for cleanup.

**Why:** This ensures consistent test execution and easier debugging.

---

## **5. Config Management**

* `playwright.config.js` centralizes configuration:

  * `testDir` → location of tests.
  * `timeout` → maximum time for each test.
  * `retries` → retries for flaky tests (especially in CI).
  * `reporter` → defines output format (HTML, JUnit, console).
  * `use` → default test options like headless, viewport, screenshot, video, trace.
  * `projects` → run tests across multiple browsers/devices.

**Why:** Centralized config reduces repetitive setup and allows **environment flexibility**.

---

## **6. Screenshots, Videos, and Trace**

* **Screenshots:** Capture test failure context visually.
* **Video recording:** Helps debug complex UI interactions.
* **Tracing:** Complete snapshot of test execution including DOM, network, and console logs.

**Why:** Artifacts are essential for **debugging failures** in CI/CD pipelines where tests run headless.

---

## **7. Environment & Test Data Management**

* Use `.env` files and `dotenv` to manage different environments.
* Store credentials, URLs, and other sensitive data outside of test code.
* Use JSON or JS files for reusable test data.

**Why:** Improves **security, scalability, and maintainability**. You can run the same tests in dev, staging, or production with minimal changes.

---

## **8. CI/CD Integration**

* Automate test execution on **push or pull request**.
* GitHub Actions is a popular choice:

  * Checkout repo, setup Node, install dependencies & browsers.
  * Run tests in **matrix** for cross-browser testing.
  * Upload artifacts and reports.
* CI/CD ensures **fast feedback** and maintains **code quality**.

**Why:** Manual testing is error-prone and slow; CI/CD enforces reliability.

---

## **9. Utilities and Helpers**

* Helpers encapsulate common reusable code (e.g., custom waits, API calls).
* Keeps test files **clean and readable**.

**Example:** Network idle wait helper:

```js
export async function waitForNetworkIdle(page, timeout = 5000) {
  await page.waitForLoadState('networkidle', { timeout });
}
```

---

## **10. Debugging Techniques**

* Headed mode shows browser UI for observation.
* `page.pause()` stops execution for interactive inspection.
* Trace viewer allows step-by-step replay of failures.
* Console logging tracks browser events and errors.

**Why:** Debugging complex UI flows requires **visual feedback and artifact inspection**.

---

## **11. Best Practices Summary**

1. Use **POM** for maintainable code.
2. Keep tests **independent and reproducible**.
3. Centralize **configuration** and **environment variables**.
4. Capture **screenshots, videos, traces** for failures.
5. Use **CI/CD pipelines** for automated cross-browser testing.
6. Maintain clean **folder structure**: `tests/`, `pages/`, `utils/`.
7. Refactor **page objects and utilities** regularly.
8. Avoid hardcoding data; use **.env** and test data files.
9. Use retries cautiously for flaky tests in CI.


