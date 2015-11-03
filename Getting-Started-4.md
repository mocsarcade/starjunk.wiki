# Let's Make Space Invaders! #

So now that you have all the tools and code needed to make a game, let's make a game! You'll eventually be building a sidescrolling shoot-em-up, so let's build something similar. Let's make the classic Space Invaders!

The game isn't that complex, but it'll require us to make a starship that the player can control with the keyboard that we'll call the "defender," who must shoot bullets or "projectiles" at the aliens (or "invaders"!) that are descending upon earth.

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

#### Loop ####

Although javascript supports all the loops that you're accustomed to, like ``for`` and ``while`` and more, it won't do us much good, since those loops don't "sleep" between each iteration. And if we don't sleep a bit, then the players won't have time to respond to our output and provide more input!

#### Keyboard ####

At any time during the loop, we want to be able to "poll" the state of the keyboard, so we know what keys the players are hitting! You can use this utility, which tracks when keys are pushed and released.

#### Renderer ####

This is what it's all about! Putting cool stuff on the screen for the players to see! And there is nothing better than HTML and CSS and JS for putting stuff on the screen. We use this to draw things to the screen.

#### Images ####

In the "./images" directory, we have a bunch of images of starships of all kinds and colors and shapes and sizes. We also have some backgrounds as well. We'll be importing these for our game.

## Write some code ##

To start, boot up a build server.

    $ node build server

Now open up ``index.js``, which is the entry file for all our javascript.

Let's keep it simple, and make sure everything is working.

    console.log("Hello World!!")

To check if this worked, open up the devtools in chrome, and look in the console. Do you see the message you are logging? This is super useful, so usually keep the console open while you work. Any errors you make will be logged here!

To make sure that your server is working, go ahead and edit the message to something like ``Hello World! How are you?``, and once you save the file, you'll see it automatically refresh the page with the new message. How cool is that?

Now I want to encourage you to type out all this code yourself; you'll learn so much more if you have to actually program it, instead of just copying and pasting it yourself.

tl;dr: Say no to copy-pasta.

### Let's draw a square ###

Now let's put a shape on the screen. We need to use the renderer, so we need to import it.

    var Renderer = require("./scripts/Renderer.js")

In javascript, we use the ``require`` command to import other files. We have to pass the relative path between the file we're currently in and the file we want. A "relative" path means we always include that ``./`` in the path, which in our case, is the folder that ``index.js`` is in, or "./source".

This ``require`` will explicitly return a value, just like all functions we run, which we can save into a variable. We can call this variable whatever we want, but as a convention, it's just easier to understand if we name the variable the same thing as the file, capitalization and all.

So now we have imported the renderer. Now we can use the ``Renderer`` variable as a renderer. Heck, we can even log it.

    console.log(Renderer)

If you open your console, what do you see? The renderer we just imported isn't some mystical magical black box; it's an object with variables and functions, just like everything else we'll be working with here.

[insert screenshot of the Renderer in devtools]

If you haven't yet, go ahead and remove the ``console.log`` statements; they're useful for developing and debugging, but you don't ever want to leave too many logs in your script at once, or you might get confused what was logged from where. If you're done with a log, be sure to remove it!

So now let's render that square. As dictated in the arguments for the renderer, it asks you pass it an object of different attributes it should render. And it specifies default values for each attribute, so you can provide it as much or as little as you want. For now, let's draw a red square:

    Renderer.render({
        x: 20, y: 40,
        color: "red"
    })

[image of red square]

Go ahead and try messing with different values for x and y, as well as swapping in different colors. As described in the docs, these all map to CSS, so color will accept any string from RGB values like "rgb(255, 0, 0)" to hex like "#F00" or "#FF0000" to default color names like "red". x and y should be numbers, and although whole numbers (integers) are recommended, it'll definitely try it's best to render a fractional pixel.

[gif of different positions and colors]

### Adding an image to the square ###

Instead of just a color, let's import an image to use.

    Renderer.render({
        x: 20, y: 40,
        image: require("./images/starship.png")
    })

By default, the width and height of a rendered entity is something like 32 by 32, but you can change that if you want to fit the image better.

    Renderer.render({
        x: 20, y: 40,
        width: 40, height: 40,
        image: require("./images/starship.png")
    })

### Moving the image with the keyboard ###

Now let's the loop up in here!

    var loop = new Loop(function() {
        console.log("Hello World!!")
    })

If you open up your console, you'll see it spewing out "Hello World!" at sixty times a second. You can change the usual FPS, but it shouldn't be necessary.

If you import the Keyboard now, we can use it in the loop.

    var Keyboard = require("./systems/Keyboard")
    
    var loop = new Loop(function() {
        console.log(Keyboard.isDown("W"))
    })

Now instead of printing just a string, it's printing a boolean, that changes between true or false if you are holding down the "W" key! As per the docs, you can use any string provided in ``vkey``.

Now instead of just printing out the boolean state of that key, let's use it to print out that string, but conditionally.

    var loop = new Loop(function() {
        if(Keyboard.isDown("W")) {
            console.log("Hello World!")
        }
    })

Or maybe not a string, but increase a variable between each iteration that the key is held down.

    var x = 0

    var loop = new Loop(function() {
        if(Keyboard.isDown("W")) {
            x += 1
            console.log(x)
        }
    })

And now what if we used that variable to render the thing on the screen?

    var x = 0

    var loop = new Loop(function() {
        if(Keyboard.isDown("W")) {
            x += 1
        }
        Renderer.render({x: x, y: 40})
    })

Whoa! We're moving a square on the screen! Now we can make a game. :]

### Adding more squares as enemies ###

        make x for enemy
        move enemy left and right each tick
        but what if we want more enemies?
        move enemies to class
        instantiate two copies of the class with constructor
                enemy1 and enemy2
        generate many enemies into an array
        might as well move player to a class as well
        implement enemy behaviors
                move not just left and right, but also down
                constructor should be able to supply how far to strafe
                constructor takes object, not individual parameters
                when reach certain point down, trigger game over
                move faster depending on number of enemies alive
        refactoring
                move all data to umbrella data json
                        console.log(window.data) //cool huh?
                        window.data.~~ //manipulate it! cool huh?
                move all classes to separate files?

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
