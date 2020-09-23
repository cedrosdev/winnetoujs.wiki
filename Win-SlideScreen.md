> Actual version compatibility: 2.0.1

> Migration guide from ^1

> Now win-slidescreen uses class design pattern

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
// to use in mobile version use 'SlideScreenMobile' instead. 
import { SlideScreen } from "../node_modules/win-slidescreen/src/slideScreen.js";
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
// do not use query selector. Always use pure ids.
SlideScreen.make(container.ids.slideScreen, "app");
```

## Scroll

To scroll between pages, use `scroll()`

```javascript
SlideScreen.scroll(profilePage.ids.screen);
```



## Full Code

```javascript
import {
  SlideScreen
} from "../node_modules/win-slidescreen/src/slideScreen.js";
import { screen, slideScreen } from "./constructos/slideScreen.js";
import { content, bt } from "./constructos/welcome.js";
import { Winnetou } from "../node_modules/winnetoujs/src/winnetou.js";

// Register winnetou
// @ts-ignore
window.Winnetou = Winnetou;

// Winnetou router
Winnetou.createRoutes({
  "/": toPage1,
  "/profile": toPage2,
  menu,
});

// global vars
var mainPage, profilePage, menuPage;

const render = () => {
  // create slideScreen container
  const container = slideScreen().create("#app");

  // create the screens inside de main container
  mainPage = screen().create(container.ids.slideScreen);
  profilePage = screen().create(container.ids.slideScreen);
  menuPage = screen().create(container.ids.slideScreen);

  // initialize the slideScreen business logic
  SlideScreen.make(container.ids.slideScreen, "app");

  // add some content to the pages
  content({ text: "Main Page" }).create(mainPage.ids.screen);
  bt({
    text: "Go to profile",
    action: "Winnetou.navigate('/profile')",
  }).create(mainPage.ids.screen);
  content({ text: "Profile Page" }).create(profilePage.ids.screen);
  bt({ text: "Back Home", action: "Winnetou.navigate('/')" }).create(
    profilePage.ids.screen
  );
  bt({ text: "MENU", action: "Winnetou.pass('menu')" }).create(
    profilePage.ids.screen
  );
  content({ text: "MENU" }).create(menuPage.ids.screen);

  // turn global access
  // @ts-ignore
  window.toPage2 = toPage2;
  // @ts-ignore
  window.toPage1 = toPage1;
};

render();

function toPage2() {
  SlideScreen.scroll(profilePage.ids.screen);
}

function toPage1() {
  SlideScreen.scroll(mainPage.ids.screen);
}

function menu() {
  SlideScreen.scroll(menuPage.ids.screen);
}


```



