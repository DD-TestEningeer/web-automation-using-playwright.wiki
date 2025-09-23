### Web Actions

| No., Tag & Name                             | Possible Action (Playwright)    | Sample Web Element                                                | How to Find (Playwright JS)                            |
| ------------------------------------------- | ------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------ |
| 1. `<a>` Anchor                             | click(), hover()                | `<a href="/home">Home</a>`                                        | `page.locator('a[href="/home"]')`                      |
| 2. `<button>` Button                        | click(), hover(), dblclick()    | `<button id="submitBtn">Submit</button>`                          | `page.locator('#submitBtn')`                           |
| 3. `<input type="text">` Text Input         | fill(), type(), clear()         | `<input type="text" id="username">`                               | `page.locator('#username')`                            |
| 4. `<input type="password">` Password Input | fill(), type()                  | `<input type="password" id="pwd">`                                | `page.locator('#pwd')`                                 |
| 5. `<input type="email">` Email Input       | fill(), type()                  | `<input type="email" id="email">`                                 | `page.locator('#email')`                               |
| 6. `<input type="number">` Number Input     | fill(), type()                  | `<input type="number" id="age">`                                  | `page.locator('#age')`                                 |
| 7. `<input type="date">` Date Picker        | fill(), type()                  | `<input type="date" id="dob">`                                    | `page.locator('#dob')`                                 |
| 8. `<input type="time">` Time Picker        | fill(), type()                  | `<input type="time" id="appt">`                                   | `page.locator('#appt')`                                |
| 9. `<input type="checkbox">` Checkbox       | check(), uncheck(), click()     | `<input type="checkbox" id="agree">`                              | `page.locator('#agree')`                               |
| 10. `<input type="radio">` Radio Button     | check(), click()                | `<input type="radio" name="gender" value="male">`                 | `page.locator('input[name="gender"][value="male"]')`   |
| 11. `<textarea>` Text Area                  | fill(), type(), clear()         | `<textarea id="comment"></textarea>`                              | `page.locator('#comment')`                             |
| 12. `<select>` Dropdown                     | selectOption()                  | `<select id="country"><option value="IN">India</option></select>` | `page.locator('#country')`                             |
| 13. `<option>` Dropdown Option              | selectOption()                  | `<option value="IN">India</option>`                               | `page.locator('select#country >> option[value="IN"]')` |
| 14. `<label>` Label                         | click(), hover()                | `<label for="username">Username</label>`                          | `page.locator('label[for="username"]')`                |
| 15. `<form>` Form                           | submit(), fill(), click()       | `<form id="loginForm"></form>`                                    | `page.locator('#loginForm')`                           |
| 16. `<div>` Container                       | click(), hover(), textContent() | `<div class="card">Card</div>`                                    | `page.locator('div.card')`                             |
| 17. `<span>` Container/Text                 | click(), hover(), textContent() | `<span id="status">Active</span>`                                 | `page.locator('#status')`                              |
| 18. `<p>` Paragraph                         | textContent(), hover()          | `<p>Paragraph text</p>`                                           | `page.locator('p')`                                    |
| 19. `<h1>` Heading 1                        | textContent(), hover()          | `<h1>Title</h1>`                                                  | `page.locator('h1')`                                   |
| 20. `<img>` Image                           | getAttribute('src'), click()    | `<img src="logo.png" alt="Logo">`                                 | `page.locator('img[alt="Logo"]')`                      |

