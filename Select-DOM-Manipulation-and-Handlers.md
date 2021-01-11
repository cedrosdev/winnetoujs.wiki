As we said earlier, WinnetouJs loves vanillaJs, but we know how manipulating the DOM can give us a headache. That is why Winnetou brings with it the "select" method to help make DOM manipulations easier.

All child methods of select are documented with jsdoc, so the VSCode auto complete will work very well.

The basic syntax is `Winnetou.select(selector).method([arguments])`

```javascript
/**
 * selectApp.js
 * Demonstrates how the WinnetouJs select method works in real world.
 *
 * winnetoujs.org
 */

import { Winnetou } from "../node_modules/winnetoujs/src/winnetou.js";
import {
  h1,
  button,
  card,
  hiddenDiv,
  div,
} from "./constructos/componentsTest.js";
// @ts-ignore
window.Winnetou = Winnetou;

h1({ text: "selectApp.js" }).create("#app");

let myDiv = div({ text: "hello world" }).create(
  "#app"
);

let myDiv2 = div({ text: "hello world" }).create(
  "#app"
);

let myDiv3 = div({
  text: "hello world, i'm div3",
}).create("#app");

let hiddenDiv_ = hiddenDiv({
  text: "I'm a hidden div",
}).create("#app");

Winnetou.select(myDiv.ids.div)
  .html("changed")
  .css("backgroundColor", "#eee")
  .toggleClass("blue");

Winnetou.select(myDiv2.ids.div).hide();
Winnetou.select(myDiv3.ids.div).hide();

Winnetou.select(hiddenDiv_.ids.hiddenDiv).show();

Winnetou.select(myDiv3.ids.div).show();

```

## Child Methods List
- html(htmlContentString) - sets inner html of constructo
- remove() - removes a constructo from the DOM
- getHtml() - get innerHtml from constructo
- getText() - get only text inside a constructo
- append(htmlContentString) - appends html
- prepend(htmlContentString) - prepends html
- css(property, value) - change css of a constructo. [List of properties.](https://www.w3schools.com/JSREF/dom_obj_style.asp)
- toggleClass(className) - toggles class
- addClass(className) - adds class
- removeClass(className) - removes class
- hide() - hides a constructo
- show() - shows a constructo
- getWidth() - get width of a constructo
- getHeight() - get height of a constructo
- getLeft() - get left of a constructo
- getTop() - get top of a constructo
- getGlobalPosition() - get getGlobalPosition
- getVal() - get value
- setVal(newValue) - sets value
- setAttr(attr, value) - sets attr
- getAttr(attr) - get attr value
- isChecked() - return true if is checked
- getFile() - get file info 
- enable() - turn button clickable
- disable() - turn button disabled


## Event Handler **(Deprecated in version 1.7)**

> Deprecation Note: This feature will be removed in next major version, please update your code to use listen method instead.

WinnetouJs brings a solution in event handler so that you do not worry about the scope of the event, that is, you can create a construct after you have declared the event handler, which will still be assigned correctly. It also prevents the same event from being assigned twice, testing the past function to make sure it has not already been assigned.

```javascript
Winnetou.on("change", myForm.ids.input, e => {
  let val = Winnetou.select(e).getVal();
  Winnetou.setMutable("inputForm", val);
});
```
The function's return will be the triggered element. You can pass it directly to a select or retrieve your id using `e.id`.

WinnetouJs also brings a solution for touchscreen devices, changing the click through the touchstart.

```javascript
Winnetou.click(h1_.ids.h1, e => {
  div({ text: e.id }).create("#app");
});
```
## New in version 1.4.6
We add a remove option to exclude child nodes from trigger event. Remove is an array of elementSelectors.

```javascript
Winnetou.click(
      `.modalBack`,
      e => {
        window.history.go(-1);
      },
      { remove: [".modal"] }
    );
```

### Complex example

```javascript
/**
 * selectApp.js
 * Demonstrates how the WinnetouJs select methods works in real world.
 *
 * winnetoujs.org
 */

import { Winnetou } from "../node_modules/winnetoujs/src/winnetou.js";
import {
  h1,
  button,
  card,
  div,
  form,
} from "./constructos/componentsTest.js";
// @ts-ignore
window.Winnetou = Winnetou;

h1({ text: "selectApp.js" }).create("#app");

let div_ = div({ text: "I'm a div." }).create("#app");

/**
 * The callback will return de action target
 * The id can be accessed by e.id
 * and the select method can be used
 * just passing e as parameter.
 */

Winnetou.on("click", ".simpleDiv", e => {
  console.log(e.id);
  Winnetou.select(e).css("backgroundColor", "black");
});

div({ text: "Another DIV" }).create("#app");

let h1_ = h1({ text: "onclick h1" }).create("#app");

Winnetou.select(".simpleDiv")
  .css("backgroundColor", "red")
  .css("color", "white")
  .css("padding", "20px")
  .css("margin", "20px")
  .css("fontSize", "20px");

/**
 * Event handler with duplicated callbacks will be ignored
 * so this function below will be triggered only once
 */

Winnetou.on("click", ".simpleDiv", e => {
  console.log("I'm the second handler.", e.id);
});
Winnetou.on("click", ".simpleDiv", e => {
  console.log("I'm the second handler.", e.id);
});

/**
 * Winnetou click determine if client device is touch
 * and sets click handler to touchstart,
 * fallbacks to ordinary click
 */
Winnetou.click(h1_.ids.h1, e => {
  div({ text: e.id }).create("#app");
});


div({ text: "Change handler, press tab to see" }).create("#app");
let myForm = form().create("#app");

div({ text: { mutable: "inputForm" } }).create("#app");

Winnetou.on("change", myForm.ids.input, e => {
  let val = Winnetou.select(e).getVal();
  Winnetou.setMutable("inputForm", val);
});

div({ text: "keyup handler, just write some text" }).create("#app");
let myForm2 = form().create("#app");

div({ text: { mutable: "inputForm2" } }).create("#app");

Winnetou.on("keyup", myForm2.ids.input, e => {
  let val = Winnetou.select(e).getVal();
  console.log("val :>> ", val);
  Winnetou.setMutable("inputForm2", val);
});
```

