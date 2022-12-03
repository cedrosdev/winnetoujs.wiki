> Migration guide from v1.1.1
> Strings now is a default export, so update your code like below.

```javascript
import Strings from "./_strings.js";
```

One of WinnetouJs' most powerful tools is translate. With this method it is possible to have all the phrases, titles, texts and labels in an xml file separate from the code and with just one method we can change which xml file the application will feed on.

For that we have two methods, the lang and the changeLang.

To begin you must define the `defaultLang` in win.config.js. The defaultLang name is the name of the default xml file for your application's text.You also need to have already declared the translationsPath in win.config.js, as the translation files must be inside the translate folder inside the translationsPath folder. Remember that the translation changes only work in applications that have a back-end and that the `translationsPath` must be from the public folder.

```javascript
defaultLang: "en-us",
translationsPath: "/",
```

## Creating a json translation file

WinnetouJs now supports a json translation file format, that supports native vscode duplicated warnings.
`./translations/en-us.json`

```json
{
  "welcome": "Welcome to new Winnetou Translations.",
  "title": "This is your title"
}
```

## Creating a xml translation file [deprecated]

A translation file is an xml file containing all the phrases that we will use in the application.

`./translations/en-us.xml`

```xml
<winnetou>
	<welcome>
		Congratulations! Your winnetoujs app is health and running.
	</welcome>
        <user>User Name: </user>
</winnetou>

```

## Winnetou.updateTranslation

In order to use the new json translations format, you need to use updateTranslation method.

```javascript
Winnetou.updateTranslations(Strings).then(() => render());
```

## Winnetou.lang() [deprecated]

Winnetou.lang () is responsible for starting our application using a translation file, since using translation files is not mandatory in a Winnetou app.

Once the defaultLang is defined in win.config.js, wbr will automatically generate a file with the strings for use in the app. This file will be in "./js/\_strings.js" and will contain all the translation strings.

```javascript
import { Winnetou } from "../node_modules/winnetoujs/src/winnetou.js";
import Strings from "./_strings.js";
// @ts-ignore
window.Winnetou = Winnetou;

// Needs to pass the Strings instance as parameter
// the second parameter is the initializing function without
// the call (), just the function name
Winnetou.lang(Strings, render);
```

## Winnetou.changeLang()

It will change the translation file and save it in the customer's memory, the next time he accesses the application, it will load with the chosen language.

```javascript
Winnetou.changeLang("pt-br");
```

## Full Code

```javascript
/**
 * TranslateApp.js
 * Demonstrates how the WinnetouJs translations method works in real world.
 *
 * winnetoujs.org
 */

import { Winnetou } from "../node_modules/winnetoujs/src/winnetou.js";
import { button, div, h1 } from "./constructos/componentsTest.js";
import Strings from "./_strings.js";
// @ts-ignore
window.Winnetou = Winnetou;

// Needs to pass the Strings instance as parameter
// the second parameter is the initializing function without
// the call (), just the function name
Winnetou.lang(Strings, render);

function render() {
  h1({ text: "TranslateApp Test" }).create("#app");
  div({ text: Strings.welcome }).create("#app");
  button({
    text: "PT-BR",
    action: "Winnetou.changeLang('pt-br')",
  }).create("#app");
  button({
    text: "EN_US",
    action: "Winnetou.changeLang('en-us')",
  }).create("#app");
}
```
