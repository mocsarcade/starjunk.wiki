# The Javascript Cookbook #

This page is a handful of useful "recipes" for coding in javascript.

## Scripts ##

### How to import a script ###

```js
var script1 = require("./script1")           // import script from the same directory.
var script2 = require("./directory/script2") // import script from a child directory.
var script3 = require("../script3")          // import script from the parent directory.
```

### How to import a script from NPM ###

If you find a module you want to use in your game, such as Pixi, run ``npm install --save pixi.js`` in the root directory of the project.

```js
var Pixi = require("pixi.js")
```

Notice how importing modules that were downloaded from NPM don't have a relative path? Be sure to leave out the "./" when importing an NPM module.

## Media ##

### How to import an image ###

```js
var image = require("./image.png")

// ``image`` now holds a datauri string, like "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAUAAAAFCAYAAACNbyblAAAAHElEQVQI12P4//8/w38GIAXDIBKE0DHxgljNBAAO9TXL0Y4OHwAAAABJRU5ErkJggg=="
```

We support pngs, jpgs, gifs, and svgs. The variable now holds a base 64 encoded "data uri" representation of the image.

### How to make a script that can be imported ###

```js
var Message = "Hello World"
module.exports = Message
```

### How to play a sound ###

```js
var sound = new Audio(require("./sound.wav"))
sound.volume = 0.5
sound.play()
```

### How to play music ###

```js
var music = new Audio(require("./music.mp3"))
music.volume = 0.75
music.loop = true
music.play()
```

## Classes ##

### How to class ###

```js
class Thing {
    constructor(data) {
        this.data = data
    }
    doSubtraction(value) {
        this.data -= value
    }
    doAddition(value) {
        this.data += value
    }
}

var thing = new Thing(10)
thing.doSubtraction(4)
thing.doAddition(5)

console.log(thing.data)
```

### How to inherit classes ###

```js
class Thing {
    doSomething() {
        console.log("doing something")
    }
}

class OtherThing extends Thing {
    doSomethingElse() {
        console.log("doing something else")
    }
}

var thing = new OtherThing()
thing.doSomething()
thing.doSomethingElse()

```

## Pixi ##

### How to make a sprite ###

```js
var Pixi = require("pixi.js")

var image = require("./image.png")
var sprite = new Pixi.Sprite(image)
```

### How to extend a sprite ###

```js
var Pixi = require("pixi.js")

class CoolSprite extends Pixi.Sprite {
    constructor() {
        var image = require("./image.png")
        super(image)
    }
}

var sprite = new CoolSprite()
```

### ###

```js
```

### ###

```js
```

### ###

```js
```

### ###

```js
```

### ###

```js
```

### Game Logic ###

### How to get distance between two sprites ###

```js
var x = a.position.x - b.position.x
var y = a.position.y - b.position.y

var distance = Math.sqrt((x * x) + (y * y))
```

### How to get angle between two sprites ###

```js
var x = b.position.x - a.position.x
var y = b.position.y - a.position.y

var angle = Math.atan2(y, x) * 180 / Math.PI // in degrees
```

### How to get circular collision between two sprites ###

```js
```

### How to get rectangular collision between two sprites ###

```js
```

### ###

```js
```

### ###

```js
```

### ###

```js
```

## Game Utility ##

### How to run a loop ###

Using [Afloop](https://github.com/ehgoodenough/afloop), this function will be run once every frame, and is passed the delta between each frame, given in seconds.

```js
var loop = new Afloop(function(delta) {
    console.log(delta)
})
```

### How to get a URL Query ###

```js
var getURLQuery = function(name) {
    name = name.replace(/[\[]/, "\\[").replace(/[\]]/, "\\]")
    var regex = new RegExp("[\\?&]" + name + "=([^&#]*)")
    var results = regex.exec(location.search)
    return results === null ? "" : decodeURIComponent(results[1].replace(/\+/g, " "))
}


```