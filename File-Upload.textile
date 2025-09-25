# 📌 Playwright – File Upload

📍 **Demo Site:** [File Upload – https://the-internet.herokuapp.com/upload](https://the-internet.herokuapp.com/upload)

### 🔹 1. Upload using `setInputFiles`

```javascript
await page.goto('https://the-internet.herokuapp.com/upload');

// Select file input and set file
await page.setInputFiles('input[type="file"]', 'tests/test-data/sample.txt');

// Click upload button
await page.click('#file-submit');

// Assert upload success
await expect(page.locator('#uploaded-files')).toHaveText('sample.txt');
```

---

### 🔹 2. Upload multiple files

```javascript
await page.setInputFiles('input[type="file"]', [
  'tests/test-data/file1.txt',
  'tests/test-data/file2.txt'
]);
```

---

### 🔹 3. Remove uploaded file

```javascript
await page.setInputFiles('input[type="file"]', []);  // clears selection
```

---

✅ **Key Notes:**

* Use **`page.setInputFiles()`** → works directly with `<input type="file">`.
* Supports **single / multiple / clearing** files.
* Paths are relative to the test root directory.

---
