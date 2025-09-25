# 📌 Playwright Popup Handling Notes

---

## 🔹 1. **Browser Window / Tab Popups**

New tabs/windows open after a click.
📍 **Demo Site:** [Popup Test – https://www.w3schools.com/jsref/met_win_open.asp](https://www.w3schools.com/jsref/met_win_open.asp)

```js
// Handle new tab/window popup
const [popup] = await Promise.all([
  page.waitForEvent('popup'),       // wait for popup
  page.click('a[target="_blank"]')  // action that triggers popup
]);

await popup.waitForLoadState();
console.log(await popup.title());
await popup.close();
```

---

## 🔹 2. **JavaScript Alert**

Simple alert with **OK** button.
📍 **Demo Site:** [Alert Box – https://the-internet.herokuapp.com/javascript_alerts](https://the-internet.herokuapp.com/javascript_alerts)

```js
page.once('dialog', async dialog => {
  console.log('Alert message:', dialog.message());
  await dialog.accept(); // click OK
});
await page.click('button[onclick="jsAlert()"]');
```

---

## 🔹 3. **JavaScript Confirm**

Confirm dialog with **OK / Cancel**.
📍 **Demo Site:** [Confirm Box – https://the-internet.herokuapp.com/javascript_alerts](https://the-internet.herokuapp.com/javascript_alerts)

```js
page.once('dialog', async dialog => {
  console.log('Confirm message:', dialog.message());
  await dialog.dismiss(); // click Cancel
});
await page.click('button[onclick="jsConfirm()"]');
```

---

## 🔹 4. **JavaScript Prompt**

Prompt dialog with text input.
📍 **Demo Site:** [Prompt Box – https://the-internet.herokuapp.com/javascript_alerts](https://the-internet.herokuapp.com/javascript_alerts)

```js
page.once('dialog', async dialog => {
  console.log('Prompt message:', dialog.message());
  await dialog.accept('Playwright User'); // send text + OK
});
await page.click('button[onclick="jsPrompt()"]');
```

---

## 🔹 5. **Authentication Popup (Basic Auth)**

Username/password popup before entering site.
📍 **Demo Site:** [Auth Demo – https://the-internet.herokuapp.com/basic_auth](https://the-internet.herokuapp.com/basic_auth)

```js
const context = await browser.newContext({
  httpCredentials: {
    username: 'admin',
    password: 'admin'
  }
});
const page = await context.newPage();
await page.goto('https://the-internet.herokuapp.com/basic_auth');
```

---

# ✅ Summary

* **New window/tab →** `page.waitForEvent('popup')`
* **Alert →** `dialog.accept()`
* **Confirm →** `dialog.accept()` / `dialog.dismiss()`
* **Prompt →** `dialog.accept('text')`
* **Auth popup →** `httpCredentials` in context


**JavaScript version (Playwright Test)**:

---

```javascript
// popup-handling.spec.js
// Playwright demo tests for handling different popups
// Run with: npx playwright test popup-handling.spec.js --headed

import { test, expect } from '@playwright/test';

test.describe('Playwright Popup Handling Demo', () => {

  // 1. New Window / Tab Popup
  test('Handle new window/tab popup', async ({ page }) => {
    // Open demo site
    await page.goto('https://www.w3schools.com/jsref/met_win_open.asp');

    // Wait for popup while clicking a link that opens in new window
    const [popup] = await Promise.all([
      page.waitForEvent('popup'),
      page.click('a[target="_blank"]')  // This opens a new window/tab
    ]);

    await popup.waitForLoadState();
    console.log('Popup title:', await popup.title());

    // Close the popup
    await popup.close();
  });

  // 2. JavaScript Alert
  test('Handle JavaScript Alert', async ({ page }) => {
    await page.goto('https://the-internet.herokuapp.com/javascript_alerts');

    // Listen for dialog and accept
    page.once('dialog', async dialog => {
      console.log('Alert says:', dialog.message());
      await dialog.accept(); // Click OK
    });

    await page.click('button[onclick="jsAlert()"]');
    await expect(page.locator('#result')).toHaveText('You successfully clicked an alert');
  });

  // 3. JavaScript Confirm
  test('Handle JavaScript Confirm (Cancel)', async ({ page }) => {
    await page.goto('https://the-internet.herokuapp.com/javascript_alerts');

    page.once('dialog', async dialog => {
      console.log('Confirm says:', dialog.message());
      await dialog.dismiss(); // Click Cancel
    });

    await page.click('button[onclick="jsConfirm()"]');
    await expect(page.locator('#result')).toHaveText('You clicked: Cancel');
  });

  // 4. JavaScript Prompt
  test('Handle JavaScript Prompt', async ({ page }) => {
    await page.goto('https://the-internet.herokuapp.com/javascript_alerts');

    page.once('dialog', async dialog => {
      console.log('Prompt says:', dialog.message());
      await dialog.accept('Playwright User'); // Enter text and click OK
    });

    await page.click('button[onclick="jsPrompt()"]');
    await expect(page.locator('#result')).toHaveText('You entered: Playwright User');
  });

  // 5. Authentication Popup (Basic Auth)
  test('Handle Authentication popup (Basic Auth)', async ({ browser }) => {
    // Create a new browser context with credentials
    const context = await browser.newContext({
      httpCredentials: {
        username: 'admin',
        password: 'admin'
      }
    });

    const page = await context.newPage();
    await page.goto('https://the-internet.herokuapp.com/basic_auth');

    await expect(page.locator('p')).toContainText('Congratulations! You must have the proper credentials.');
  });

});
```

---

# 📘 Documentation (Summary inside Code)

* **New Window / Tab:**

  * Use `page.waitForEvent('popup')` in parallel with the click.
  * Treat popup as `Page` object.

* **JavaScript Alerts:**

  * Use `dialog.accept()` to click **OK**.

* **JavaScript Confirms:**

  * Use `dialog.accept()` for **OK**, `dialog.dismiss()` for **Cancel**.

* **JavaScript Prompts:**

  * Use `dialog.accept('text')` to enter value.

* **Authentication Popups:**

  * Use `httpCredentials` when creating browser context.

---

