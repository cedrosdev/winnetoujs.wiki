If we are not careful using icons in our application it can be a problem as we may be carrying more icons than we are actually using and penalizing the user with an unnecessary load of data being trafficked. Therefore, WinnetouJs uses a different way of using icons. You should place your icons in svg format inside your icon folder and let WBR transform only the icons that you will actually use in javascript classes.

If you have for example "./icons/trash.svg", WBR will compile to "./js/constructos/_icons.js" and importing this file we will have the class "trash()", You can separate the icons into folders and subfolders, like this:

```
./icons/trash.svg
./icons/like.svg
// ./js/constructos/_icons.js

./icons/material/home.svg
// ./js/constructos/_icons_material.js

./icons/dark/home.svg
// ./js/constructos/_icons_dark.js
```

The icons have only one element, class, which serves to associate a style to the icon, remember, to change icon color user `fill` css property.

To get correctly behavior using colored icons, use `coloredIcons` folder instead. 

```javascript
/**
 * iconsApp.js
 * Demonstrates how the WinnetouJs icons method works in real world.
 *
 * winnetoujs.org
 */

import { Winnetou } from "../node_modules/winnetoujs/src/winnetou.js";
import { h1 } from "./constructos/componentsTest.js";

import { icons_star } from "./constructos/_icons.js";
// @ts-ignore
window.Winnetou = Winnetou;

h1({
  text: `${icons_star({
    class: "smallIcon",
  }).constructoString()} iconsApp.js`,
}).create("#app");

icons_star().create("#app");

```

## Dualtone Icons

Place then in `icons` default folder. It's not colored.

```css
 svg {
      width: 30px;
      height: 30px;
      .fa-primary {
        fill: green;
      }
      .fa-secondary {
        fill: #72c308;
      }
    }
```

