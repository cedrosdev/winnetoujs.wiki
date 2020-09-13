The current css now allows us to work with variables within the css and change them via javascript. That is why WinnetouJs implements the newTheme method, responsible for dynamically changing themes within web applications.

First, our app has to be using the variables created to create your style sheets.

```css
:root {
  --main-bg-color: #222;
  --main-fg-color: #eee;
}
body,
html {
  background-color: var(--main-bg-color);
  color: var(--main-fg-color);
}
```

Now we can create our themes and change them at any time. The themes will be saved next to the client and will be loaded the next time the user uses the application.

```javascript
/**
 * tablesApp.js
 * Demonstrates how the WinnetouJs tables constructo method works in real world.
 *
 * winnetoujs.org
 */

import { Winnetou } from "../node_modules/winnetoujs/src/winnetou.js";
import { h1, button } from "./constructos/componentsTest.js";
import { table, tr } from "./constructos/welcome.js";
// @ts-ignore
window.Winnetou = Winnetou;
// @ts-ignore
window.lightTheme = lightTheme;
// @ts-ignore
window.darkTheme = darkTheme;

h1({ text: "themesApp.js" }).create("#app");

button({ text: "Light Theme", action: "lightTheme()" }).create(
  "#app"
);

button({ text: "Dark Theme", action: "darkTheme()" }).create("#app");

function lightTheme() {
  Winnetou.newTheme({
    "--main-bg-color": "#fff",
    "--main-fg-color": "#333",
  });
}

function darkTheme() {
  Winnetou.newTheme({
    "--main-bg-color": "#222",
    "--main-fg-color": "#eee",
  });
}

```

