WinnetouJs believes in the strength of sass, so it already brings with it an onboard SASS transpiler. But that doesn't make you obliged to use sass, css can be used normally.

You can separate your project into several sass (or css) files so that the tranpiler will bring them all together in a single bundle `./Release/winnetouBundle.min.css`.

Take care that your @uses and @imports sass do not come from the same sass folder defined in win.config.js, with the risk of the file being imported twice. Create a folder out of context if you want to use sass variables or mixins.
