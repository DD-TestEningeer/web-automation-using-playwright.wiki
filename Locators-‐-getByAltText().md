### Locators ‐ getByAltText()


**refined table for `getByAltText(...)`** with **unique element types** and the **Sample Web Element in the 2nd column**:

| # | Sample Web Element                                                                 | Syntax Example                         | Possible Actions                                                                                        |
| - | ---------------------------------------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 1 | `<img src="logo.png" alt="Company Logo">`                                          | `getByAltText('Company Logo')`         | `.click()`, `.hover()`, `.isVisible()`, `.scrollIntoViewIfNeeded()`, `.getAttribute()`, `.screenshot()` |
| 2 | `<area shape="rect" coords="34,44,270,350" href="page.html" alt="Clickable Area">` | `getByAltText('Clickable Area')`       | `.click()`, `.hover()`, `.isVisible()`, `.scrollIntoViewIfNeeded()`, `.getAttribute()`, `.screenshot()` |
| 3 | `<input type="image" src="submit.png" alt="Submit Button">`                        | `getByAltText('Submit Button')`        | `.click()`, `.hover()`, `.isVisible()`, `.scrollIntoViewIfNeeded()`, `.getAttribute()`, `.screenshot()` |
| 4 | `<object data="model.obj" alt="3D Model Preview"></object>`                        | `getByAltText('3D Model Preview')`     | `.click()`, `.hover()`, `.isVisible()`, `.scrollIntoViewIfNeeded()`, `.getAttribute()`, `.screenshot()` |
| 5 | `<applet code="game.class" alt="Applet Preview"></applet>`                         | `getByAltText('Applet Preview')`       | `.click()`, `.hover()`, `.isVisible()`, `.scrollIntoViewIfNeeded()`, `.getAttribute()`, `.screenshot()` |
| 6 | `<figure><img src="diagram.png" alt="Illustration Diagram"></figure>`              | `getByAltText('Illustration Diagram')` | `.click()`, `.hover()`, `.isVisible()`, `.scrollIntoViewIfNeeded()`, `.getAttribute()`, `.screenshot()` |
| 7 | `<svg><image xlink:href="icon.svg" alt="SVG Icon"></image></svg>`                  | `getByAltText('SVG Icon')`             | `.click()`, `.hover()`, `.isVisible()`, `.scrollIntoViewIfNeeded()`, `.getAttribute()`, `.screenshot()` |

