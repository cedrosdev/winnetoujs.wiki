The creation of the bundle is very easy and is done through the babel and webpack.

You just need to determine the entry and the out in win.config.js.

```
 entry: "./js/themesApp.js",
 out: "./release",
```

and run

```
node wbr --webpack
```

and the bundle release will be in "./release/winnetouBundle.min.js" with the source map and lazy modules too.