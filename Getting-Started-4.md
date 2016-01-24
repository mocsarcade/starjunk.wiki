# Let's Make Space Invaders! #

So now that you have everything you need to make a game, let's make a game! You'll eventually be building a sidescrolling shoot-em-up, so let's build something similar. Let's make the classic Space Invaders!

The game isn't that complex, but it'll require us to make a starship that the player can control with the keyboard that we'll call the "defender," who must shoot bullets or "projectiles" at the aliens (or "invaders") that are descending upon earth.

![Space Invaders](http://i.imgur.com/738I9Rt.gif)

## Checkout the code ##

The first step is to begin by getting the code, and then before you change the code, make your own copy of the code. And this is different from forking, which is on a remote level; this is on a local-level, or branching.

    git checkout getting-started
    git checkout -b getting-started/insert-your-username-here

Who knows how many changes have been made to the "master" branch since this wikipage was written! But we can be certain that those changes have not changed the "getting-started" branch.

[insert diagram here]

## Explore the code ##

So what do we have here? A bunch of boring boilerplate, that's what. Not much to look at, but definitely look at what's there. All the important stuff, (ie the stuff we'll be working on) will be in the "./source" direction.

Most of the code should be commented with explanations and examples, so be sure to open them up.

[insert more comments about code and stuff]

## Write some code ##

To start, boot up a build server.

    $ node build server

Now open up ``index.js``, which is the entry file for all our javascript.

Let's keep it simple, and make sure everything is working.

    console.log("Hello World!!")

To check if this worked, open up the devtools in chrome, and look in the console. Do you see the message you are logging? This is super useful, so usually keep the console open while you work. Any errors you make will be logged here!

To make sure that your server is working, go ahead and edit the message to something like ``Hello World! How are you?``, and once you save the file, you'll see it automatically refresh the page with the new message. How cool is that?

I want to encourage you to type out all this code yourself; you'll learn so much more if you have to actually program it, instead of just copying and pasting it yourself.

tl;dr: Say no to copy-pasta. :]

### Creating a renderer with Pixi ###

    var Pixi = require("pixi.js")
    
    var WIDTH = 80, HEIGHT = 45
    
    var renderer = Pixi.autoDetectRenderer(WIDTH, HEIGHT)
    
    renderer.roundPixels = true
    renderer.backgroundColor = 0x0F380F
    
    document.getElementById("frame").appendChild(renderer.view)
    
    var stage = new PIXI.Container()
    
    renderer.render(stage)

### Rendering the defender ###

    var defenderImage = Pixi.Texture.fromImage(require("./images/defender.png"))
    var defender = new Pixi.Sprite(defenderImage)
    stage.addChild(defender)

    defender.position.x = WIDTH / 2
    defender.position.y = HEIGHT - 2

    defender.anchor.x = 0.5
    defender.anchor.y = 1

### Moving the defender via keyboard ###

    $ npm install --save keyb
    $ npm install --save afloop

    var loop = new Afloop(function(delta) {
        console.log(delta)
    })

vkey

    var loop = new Afloop(function(delta) {
        console.log(Keyb.isDown("D"))
    })

    var loop = new Afloop(function(delta) {
        defender.position.x += delta
        renderer.render(stage)
    })

    defender.speed = 10 //pixels per second

    var loop = new Afloop(function(delta) {
        defender.position.x += defender.speed * delta
        renderer.render(stage)
    })

    var loop = new Afloop(function(delta) {
        if(Keyb.isDown("D")) {
            defender.position.x += defender.speed * delta
        }
        renderer.render(stage)
    })

    var loop = new Afloop(function(delta) {
        if(Keyb.isDown("D")) {
            defender.position.x += defender.speed * delta
        }
        if(Keyb.isDown("A")) {
            defender.position.x -= defender.speed * delta
        }
        renderer.render(stage)
    })

    var loop = new Afloop(function(delta) {
        if(Keyb.isDown("D") || Keyb.isDown("<right>") {
            defender.position.x += defender.speed * delta
        }
        if(Keyb.isDown("A") || Keyb.isDown("<left>") {
            defender.position.x -= defender.speed * delta
        }
        renderer.render(stage)
    })

### Rendering the invaders ###

var invaderImage = Pixi.Texture.fromImage(require("./images/invader1.png"))
var invader = new Pixi.Sprite(invaderImage)
stage.addChild(invader)

### Refactoring into classes ###

but what if we want more enemies?
move enemies to class
instantiate two copies of the class with constructor (enemy1 and enemy2)
generate many enemies into an array
might as well move player to a class as well

```js
var invaderImage = Pixi.Texture.fromImage(require("./images/invader1.png"))

class Invader extends Pixi.Sprite {
    constructor(x) {
        super(invaderImage)
        this.position.x = x
        this.anchor.x = 0.5
    }
    update(delta) {
        this.position.y += Math.random() * 10 * delta
    }
}

for(var x = 0; x < WIDTH; x += 20) {
    game.addChild(new Invader(x))
}

var loop = new Afloop(function(delta) {
    game.children.forEach(function(child) {
        child.update(delta)
    })
    renderer.render(game)
})
```

```js
class Defender extends Pixi.Sprite {
    constructor() {
        super(defenderImage)
        this.position.x = WIDTH / 2
        this.position.y = HEIGHT - 2
        this.anchor.x = 0.5
        this.anchor.y = 1
        this.speed = 20
    }
    update(delta) {
        if(Keyb.isDown("D") || Keyb.isDown("<right>")) {
            this.position.x += this.speed * delta
        } else if(Keyb.isDown("A") || Keyb.isDown("<left>")) {
            this.position.x -= this.speed * delta
        }
    }
}

game.addChild(new Defender())
```

### Shooting projectiles at invaders ###

        projectile class
        add to array
        on projectile collide with enemy, kill them and self
        on projectile off screen, kill projectile
        on projectile tick, move upwards
        on projectile collide with enemy
                check if that was the last enemy
                alert the player if they have won.
        make projectile on keypress (just down)
                cap amount of projectiles at any given time?
                add a delay instead?

```js
class Projectile extends Pixi.Sprite {
    constructor(x) {
        super(projectileImage)
        this.position.x = x
        this.position.y = HEIGHT - 10
        this.anchor.x = 0.5
        this.anchor.y = 0
        this.speed = 40
    }
    update(delta) {
        this.position.y -= this.speed * delta
        if(this.position.y < -this.height) {
            game.removeChild(this)
        }
    }
}
```

```js
        if(Keyb.isJustDown("<space>")) {
            game.addChild(new Projectile(this.position.x))
        }
```

```js
        game.children.forEach((child) => {
            if(child instanceof Invader) {
                if(Math.abs(child.position.y - this.position.y) < this.height
                && Math.abs(child.position.x - this.position.x) < child.width * 0.5) {
                    game.removeChild(child)
                    game.removeChild(this)
                }
            }
        })
```
### Make it play like a game ###

win/lose, alerts

```js
                    if(game.children.length == 1) {
                        if(!game.hasSeenBoss) {
                            game.hasSeenBoss = true
                            game.addChild(new BossInvader())
                        }
                    }

                    if(child instanceof BossInvader) {
                        window.alert("You've won!!")
                    }

class BossInvader extends Invader {
    constructor(x) {
        super(WIDTH / 2)
        this.scale.x *= 4
        this.scale.y *= 4
    }
}

        if(this.position.y > HEIGHT - 7) {
            window.alert("Game Over!!")
            window.location = window.location
        }
```

### Ta-daa! ###

You're done!

## Sharing your game ##

After coding your game, be sure to share it with everyone!

    $ git commit -am "Coded all of Space Invaders"
    $ git push origin getting-started

    $ ./deploy.sh

Copy the link for your game into [Slack](https://mocsarcade.slack.com/messages/starjunk).

## Almost Done ##

https://github.com/mocsarcade/starjunk/wiki/Getting-Started-5
