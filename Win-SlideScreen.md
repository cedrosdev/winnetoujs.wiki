WinnetouJs has native integration with NodeJs modules, since WBR also scans the node_modules directories to compile its constructos. That way it is easy to create and publish constructos in npm and win-slidescreen is one of them.

Made to create mobile application interfaces, win-slidescreen offers everything you need to create web applications with multiple screens, which slide on the user's screen.

Let's move on.

## Instaling

```
npm i win-slidescreen;

node wbr;
```
## Importing

Once installed and compiled, you must import it.

```javascript
import {
  make,
  scroll,
} from "../node_modules/win-slidescreen/src/slideScreen.js";
import { screen, slideScreen } from "./constructos/slideScreen.js";
```

Note that the functions are imported directly from node_modules and the constructs from the constructosOut folder, defined in win.config.js.

The slidescreen is composed of a parent container that houses all the child screens.

## Create

To create the parent container, use the slidescreen() function.

```javascript
const container = slideScreen().create("#app");
```
Now create the daughter screens that will house the content of the app.

```javascript
  mainPage = screen().create(container.ids.slideScreen);
  profilePage = screen().create(container.ids.slideScreen);
  menuPage = screen().create(container.ids.slideScreen);
```
## Make

And then make the magic happen with the `make()` function.

```javascript
make(container.ids.slideScreen, "#app");
```

## Sass

However, before we see everything working, there is still a step to go, we need to edit our sass to import the sass from win-slidescreen.

`./sass/styles.scss`
```css
@import "../node_modules/win-slidescreen/src/slideScreen.scss";
```



