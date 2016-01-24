# Exploring and Editing #

https://github.com/ehgoodenough/papercut/wiki/Getting-Started-2

## Installing dependencies ##

Included in the repository is a file named ``package.json`` which has details about the project, including dependencies to download. Run the following command, and it'll look for ``package.json`` for that list of dependencies, and then download them.

    $ npm install

If this is your first time downloading these packages, it'll take a while. Go get a cup of coffee or something. When you get back, you'll have a new directory called ``node_modules`` that has a bunch of javascript packages in it.

## Building ##

Now that you have those dependencies, you can build the project.

    $ npm run build

This will build your project. If you open the new ``build`` directory it created, what do you see? You should see the project build for web, osx, and windows. You can open up ``build/web/index.html`` in your browser to see the game. If applicable, you can also open the binary executable in either the ``build/win`` or ``build/osx`` folders.

## Exploring ##

If you look around the code, you'll see a directory named ``source``; this is where all the code goes. Look through it! You'll see three files, index.html and index.css and index.js. Open them up in your text editor! You can also open this source directory in your browser.

## Editing ##

    $ npm run build-server

This will run the build process constantly! You'll notice it blocks your terminal; this is because it is still running. If you make a change, it'll rebuild instantly!

[insert gif of building]

Make a change; put your name in index.html.