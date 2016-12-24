# The Code Cookbook #

This lists a handful of "recipes" for coding your game.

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

### How to make a script that can be imported ###

```js
var Message = "Hello World"
module.exports = Message
```

## Media ##

### How to import an image ###

```js
var image = require("./image.png")

// ``image`` now holds a datauri string, like "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAUAAAAFCAYAAACNbyblAAAAHElEQVQI12P4//8/w38GIAXDIBKE0DHxgljNBAAO9TXL0Y4OHwAAAABJRU5ErkJggg=="
```

We support pngs, jpgs, gifs, and svgs. The variable now holds a base 64 encoded "data uri" representation of the image.

### How to play a sound ###

```js
var sound = new Audio(require("./sound.wav"))
sound.volume = 0.5
sound.play()
```

### How to play music ###

```js
var music = new Audio(require("./music.mp3"))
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

## Firebase ##

### How to save data to our database ###

```js
var Firebase = require("firebase")

var firebase = new Firebase("http://mocsarcade.firebaseio.com/starjunk")
firebase.push(data)
```

### How to retrieve data from our database ###

```js
var Firebase = require("firebase")

var firebase = new Firebase("http://mocsarcade.firebaseio.com/starjunk")
firebase.on("value", function(value) {
    value = value.val()
    console.log(value)
})
```

### How to retrieve sorted data from our database ###

```js
var Firebase = require("firebase")

var firebase = new Firebase("http://mocsarcade.firebaseio.com/starjunk")
this.firebase.orderByChild("score").limitToLast(5).on("value", function(value) {
    value = value.val()
    console.log(value)
})
```

## Game Logic ##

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

## Loop ##

[Afloop](https://github.com/ehgoodenough/afloop)

### How to run a loop ###

```js
var Afloop = require("afloop")

var loop = new Afloop(function(delta) {
    console.log(delta)
})
```

## Input ##

[Keyb](https://github.com/ehgoodenough/keyb)

### How to poll the keyboard ###

```js
var Keyb = require("keyb")

var isDown = Keyb.isDown("<down>")
```

### How to poll the keyboard for multiple keys ###

```js
var Keyb = require("keyb")

var isDown = Keyb.isDown("<down>") || Keyb.isDown("<S>")
```

## Randomness ##

### How to get a random number between 0 and 1 ###

```js
var number = Math.random()
```

### How to get a random number between 0 and x ###

```js
var number = Math.floor(Math.random() * x)
```

### How to get a random number between a and b ###

```js
var number = Math.floor(Math.random() * Math.max(a, b)) + Math.min(a, b)
```

## Utility ##

### How to get a query from the URL ###

```js
function getURLQuery(name) {
    name = name.replace(/[\[]/, "\\[").replace(/[\]]/, "\\]")
    var results = new RegExp("[\\?&]" + name + "=([^&#]*)").exec(location.search)
    return results === null ? "" : decodeURIComponent(results[1].replace(/\+/g, " "))
}

// If your URL is http://127.0.0.1:1701, this will return "null".
// If your URL is http://127.0.0.1:1701?debug=true, this will return "true".
var isDebug = getURLQuery("debug")
```

## Unwritten Recipes ##

- Game Logic
  - How to get circular collision between two sprites/colliders.
  - How to get rectangular collision between two sprites/colliders.
  - How to handle movement, velocity, acceleration.
  - How to handle collision precheck/postcheck.
  - How to index entities within the scene.
  - How get and use vectors, for all sorts of operations.
  - Get random element from array. Shuffle array
  - How to debug.
  - How to do device specific stuff, building for other platforms.
  - How to tween/ease.
  - How to do audio.
  - How to poll a gamepad.
  - How to render a placeholder image.
  - How to do networked code.
  - How to do explosions, and other particle effects.
  - How to do tilemaps.
  - How to make scenes of objects, and have objects communicate.
  - How to do animation.
  - How to do UI, text, web fonts or bitmap fonts, etc.
  - How to do cameras.