The winnetou.js library arose from the need to reuse html components repeatedly within a web application, keeping syntax within classes that could be called at any time within the javascript code. However, it has evolved and today it not only solves the component problem but takes care of the entire process of creating and expanding a web application. With the now called WinnetouJs you can create a dynamic routing system within your application, you can control color themes, make translated versions, use svg icons in a light and dynamic way, control the state of your application and, after all, generate a single obfuscated and minified bundle, ready for production, without worrying about the webpack, as it is already configured together with WinnetouJs.

So let's roll up our sleeves and fall into WinnetouJs!

## WBR, the Winnetou Wizard

WBR is responsible for all the magic behind WinnetouJs and means "WinBundleRelease". It is nothing more than a js file that must be interpreted by the node in order to collect our html constructs and translate them into javascript classes usable in our code. However, WBR does much more than that, it is also responsible for watchers, who are waiting for any changes in the html of the constructs to update the classes instantly so that the changes reflect in our code and are ready for use. He is also responsible for transpiling SASS to CSS and generating bundlers, both javascript and CSS.

## Google Chrome Module Support
Modern browsers allow the import of js files as modules, so that we can create our application without the need to compile each change to see the result. In theory you could even use it that way in production, but we always encourage compilation as the final result will load faster on the client's machine.

## VS Code and JSDoc