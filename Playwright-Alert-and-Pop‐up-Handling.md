<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Playwright Alert and Pop-up Handling</h1><p>This project demonstrates how to handle JavaScript Alerts, Confirmations, Prompts, and Browser Pop-ups using Playwright with JavaScript.</p><h2>Prerequisites</h2><ul><li><p>Node.js installed</p></li><li><p>Visual Studio Code (Recommended)</p></li><li><p>Playwright installed</p></li></ul><h2>Installation</h2><h3>Clone the Repository</h3><pre><code class="language-bash">git clone &lt;repository-url&gt;
cd playwright-alert-popup-demo
</code></pre><h3>Install Dependencies</h3><pre><code class="language-bash">npm install
</code></pre><h3>Install Playwright Browsers</h3><pre><code class="language-bash">npx playwright install
</code></pre><h2>Project Structure</h2><pre><code class="language-text">playwright-alert-popup-demo
│
├── tests
│   ├── alert.spec.js
│   ├── popup.spec.js
│   └── prompt.spec.js
│
├── playwright.config.js
├── package.json
└── README.md
</code></pre><h2>Demo Websites Used</h2><h3>JavaScript Alerts</h3><p><a href="https://the-internet.herokuapp.com/javascript_alerts">https://the-internet.herokuapp.com/javascript_alerts</a></p><h3>Browser Pop-up Window</h3><p><a href="https://the-internet.herokuapp.com/windows">https://the-internet.herokuapp.com/windows</a></p><hr><h1>Test Scenarios</h1><h2>1. Handle JavaScript Alert</h2><h3>Objective</h3><p>Verify that a standard JavaScript alert can be accepted successfully.</p><h3>Actions</h3><ol><li><p>Navigate to the Alerts page.</p></li><li><p>Click "Click for JS Alert".</p></li><li><p>Capture alert message.</p></li><li><p>Accept the alert.</p></li></ol><h3>Sample Code</h3><pre><code class="language-javascript">page.on('dialog', async dialog =&gt; {
    console.log(dialog.message());
    await dialog.accept();
});
</code></pre><hr><h2>2. Handle Confirmation Alert</h2><h3>Objective</h3><p>Verify that a confirmation dialog can be dismissed.</p><h3>Actions</h3><ol><li><p>Navigate to the Alerts page.</p></li><li><p>Click "Click for JS Confirm".</p></li><li><p>Dismiss the alert.</p></li></ol><h3>Sample Code</h3><pre><code class="language-javascript">page.on('dialog', async dialog =&gt; {
    await dialog.dismiss();
});
</code></pre><hr><h2>3. Handle Prompt Alert</h2><h3>Objective</h3><p>Verify that text can be entered into a prompt dialog.</p><h3>Actions</h3><ol><li><p>Navigate to the Alerts page.</p></li><li><p>Click "Click for JS Prompt".</p></li><li><p>Enter test data.</p></li><li><p>Accept the prompt.</p></li></ol><h3>Sample Code</h3><pre><code class="language-javascript">page.on('dialog', async dialog =&gt; {
    await dialog.accept('Playwright User');
});
</code></pre><hr><h2>4. Handle Browser Pop-up Window</h2><h3>Objective</h3><p>Verify that a newly opened browser window can be handled.</p><h3>Actions</h3><ol><li><p>Navigate to the Multiple Windows page.</p></li><li><p>Click "Click Here".</p></li><li><p>Capture the newly opened window.</p></li><li><p>Verify page title.</p></li></ol><h3>Sample Code</h3><pre><code class="language-javascript">const [popup] = await Promise.all([
    page.waitForEvent('popup'),
    page.click('text=Click Here')
]);

await popup.waitForLoadState();
</code></pre><hr><h1>Execute Tests</h1><p>Run all tests:</p><pre><code class="language-bash">npx playwright test
</code></pre><p>Run a specific test file:</p><pre><code class="language-bash">npx playwright test tests/alert.spec.js
</code></pre><p>Run tests in headed mode:</p><pre><code class="language-bash">npx playwright test --headed
</code></pre><p>Run tests in Chromium:</p><pre><code class="language-bash">npx playwright test --project=chromium
</code></pre><p>Generate HTML Report:</p><pre><code class="language-bash">npx playwright show-report
</code></pre><hr><h1>Key Playwright Methods Used</h1>
Method | Purpose
-- | --
page.on('dialog') | Listen for alerts
dialog.accept() | Accept alert
dialog.dismiss() | Dismiss alert
dialog.message() | Read alert text
page.waitForEvent('popup') | Handle popup window
context.waitForEvent('page') | Handle new tab/page
popup.waitForLoadState() | Wait for popup to load

<hr><h1>Author</h1><p>Senior QA Engineer</p><p>Technologies:</p><ul><li><p>Playwright</p></li><li><p>JavaScript</p></li><li><p>Node.js</p></li><li><p>Automation Testing</p></li></ul></body></html><!--EndFragment-->
</body>
</html>