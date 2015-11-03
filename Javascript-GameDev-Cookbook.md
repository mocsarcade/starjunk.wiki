This page is a handful of useful "recipes" for developing a game in javascript.

### How to import a script ###

    var script1 = require("./script1")           // import script from the same directory.
    var script2 = require("./directory/script2") // import script from a child directory.
    var script3 = require("../script3")          // import script from the parent directory.

### How to import a script from NPM ###

If you find a module you want to use in your game, such as Pixi, run ``npm install --save pixi.js`` in the root directory of the project.

    var Pixi = require("pixi.js")

Notice how importing modules that were downloaded from NPM don't have a relative path? Be sure to leave out the "./" when importing an NPM module.

### How to import an image ###

    var image = require("./image.png")

We support pngs, jpgs, gifs, and svgs. The variable now holds a base 64 encoded "data uri" representation of the image.

### How to make a script that can be imported ###

    var Message = "Hello World"
    export default Message
