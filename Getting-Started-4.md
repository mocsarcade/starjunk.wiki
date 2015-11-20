# Let's Make Space Invaders! #

So now that you have everything you need to make a game, let's make a game! You'll eventually be building a sidescrolling shoot-em-up, so let's build something similar. Let's make the classic Space Invaders!

The game isn't that complex, but it'll require us to make a starship that the player can control with the keyboard that we'll call the "defender," who must shoot bullets or "projectiles" at the aliens (or "invaders") that are descending upon earth.

[insert screenshot with arrows pointing to invaders, defenders, and projectiles]

## Checkout the code ##

The first step is to begin by getting the code, and then before you change the code, make your own copy of the code. And this is different from forking, which is on a remote level; this is on a local-level, or branching.

    git checkout getting-started
    git checkout -b getting-started/your-name-here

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

### Moving the invaders ###

        move enemy left and right each tick

### Refactoring into classes ###

        but what if we want more enemies?
        move enemies to class
        instantiate two copies of the class with constructor
                enemy1 and enemy2
        generate many enemies into an array
        might as well move player to a class as well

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

### Make it play like a game ###

        implement enemy behaviors
                move not just left and right, but also down
                constructor should be able to supply how far to strafe
                constructor takes object, not individual parameters
                when reach certain point down, trigger game over
                move faster depending on number of enemies alive

### Ta-daa! ###

You're done!

## Sharing your code ##

        git commit -m "## your-message"
        git push origin your-new-branch
        node build --deploy
        copy into slack
        differences between space invaders and starjunk
                player can move also vertically (not just horizontally)
                never all on the screen at once; spawned
                lots of different enemy types
                lots of powerups from salvaging
                more explosions when things die
                going rightwards, not upwards? prob not
                        jamestown perspective, going upwards
                        http://store.steampowered.com/app/94200
        actual project should include
                add and remove utility for window.game

What next?
javascript catch up
how to pull requests and stuff
coding style conventions
cookbook
docs for renderer, input, loop
