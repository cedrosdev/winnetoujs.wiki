Win-animate is used to create small animations within our application. It uses the css library [animate.css] (https://animate.style/) to make the animations available and its great differential is the separation of each animation in a different sass file, making us import only the animations we actually use.

## Instalation

```
npm i win-animate;

node wbr;
```

## Sass imports

Don't forget the `animateCore.scss`

```css
@import "../node_modules/win-animate/src/animateCore.scss";
@import "../node_modules/win-animate/src/fading_entrances/fadeInDownBig.scss";
@import "../node_modules/win-animate/src/attention_seekers/headShake.scss";
```

## Javascript imports

```javascript
import { anim } from "../node_modules/win-animate/src/animate.js";
```

## How to Use

Use `anim()` function to animate a constructo.

```javascript
let h = h1({ text: "AnimateApp.js" }).create("#app");
anim("div-win-2", "headShake");
```

## Full Code

```javascript
/**
 * AnimateApp.js
 * Demonstrates how the WinnetouJs animate method works in real world.
 *
 * winnetoujs.org
 */

import { Winnetou } from "../node_modules/winnetoujs/src/winnetou.js";
import { button, div, h1 } from "./constructos/componentsTest.js";
import { anim } from "../node_modules/win-animate/src/animate.js";
// @ts-ignore
window.Winnetou = Winnetou;
// @ts-ignore
window.anim = anim;

let h = h1({ text: "AnimateApp.js" }).create("#app");

let d = div({ text: "Shake me" }).create("#app");

console.log("d.ids.div :>> ", d.ids.div);

button({
  action: `anim('div-win-2','headShake')`,
  text: "Shake text",
}).create("#app");

anim(h.ids.h1, "fadeInDownBig");

anim("div-win-2", "headShake");

```

## Thanks to

[Animate.css](https://github.com/animate-css/animate.css) 

- Daniel Eden
- Elton Mesquita
- Waren Gonzaga

for their incredible work.



