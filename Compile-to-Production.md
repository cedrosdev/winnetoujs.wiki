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

# In Deep Projects
If you are working with deep project folders and calls js files in up folders, add this dev dependencies to you main package.json on the project root, otherwise you may get some webpack errors:

```
"devDependencies": {
    "@babel/core": "^7.12.3",
    "@babel/plugin-proposal-class-properties": "^7.12.1",
    "@babel/plugin-proposal-nullish-coalescing-operator": "^7.12.1",
    "@babel/plugin-proposal-optional-chaining": "^7.12.1",
    "@babel/plugin-transform-runtime": "^7.12.1",
    "@babel/preset-env": "^7.12.1",
    "@babel/runtime": "^7.12.1",
    "babel-loader": "^8.1.0",
    "babel-preset-es2015": "^6.24.1",
    "babel-preset-stage-0": "^6.24.1",
    "webpack": "^5.2.0"
  }
```
