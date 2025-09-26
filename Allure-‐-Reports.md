````markdown
# Allure Report Integration with Playwright

## 1. Install Dependencies

npm install -D allure-commandline
npm install -D @playwright/test allure-playwright
````

## 2. Update `playwright.config.ts`

```ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  reporter: [
    ['list'],
    ['allure-playwright']
  ],
  use: {
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    trace: 'retain-on-failure',
  },
});
```

## 3. Run Tests

```bash
npx playwright test
```

## 4. Generate Allure Report

```bash
npx allure generate ./allure-results --clean -o ./allure-report
npx allure open ./allure-report
```

## 5. Add Metadata

```ts
import { test } from '@playwright/test';
import { allure } from 'allure-playwright';

test('Login test with allure', async ({ page }) => {
  allure.label('owner', 'QA Team');
  allure.epic('Authentication');
  allure.feature('Login');
  allure.severity('critical');

  await page.goto('https://demo.playwright.dev/todomvc');
  await page.screenshot({ path: 'screenshot.png' });
  allure.attachment('Screenshot', 'screenshot.png', 'image/png');
});
```

## 6. Useful Commands

```bash
rm -rf allure-results allure-report
npx playwright test && npx allure generate allure-results --clean -o allure-report && npx allure open allure-report
```

```
```
