# Installing and Downloading #

The first step is to set up your development environment by installing the tools and downloading the code. If you have any issues at all, be sure to reach out to me at ehgoodenough@gmail.com.

## Installing the Tools ##

#### NodeJS ####

Node is a native javascript interpreter, so you write javascript for not only the browser but also the terminal. You can install it from the binaries provided at [www.nodejs.org](http://nodejs.org). You can also install it via homebrew or aptitude, but be warned this will install it as ``nodejs`` and not ``node``.

To test that you've installed everything correctly, try to access it from the terminal.

    $ node --version
    $ npm --version

If they print out their versions, then you've successfully installed them. But if you get any errors, your ``node`` or ``npm`` might not be in your ``PATH``.

#### Git ####

Git is a version control system. We use it to handle saving and sharing your code. It integrates with Github, so you can push you code here. You can install it via [www.git-scm.com](https://git-scm.com).

To test that you've installed everything correctly, try to access it from the terminal.

    $ git --version

#### Chrome ####

Chrome is an awesome browser. And although our game will be playable on all the browsers, we particularly support Chrome, since we're bundling the game with the chromium executable. You can install it via [www.google.com/chrome](https://www.google.com/chrome).

#### Atom? ####

Atom is an awesome editor. If you don't have a plain-text editor yet, now is a good time to install one! You can use whatever you want, but I recommend Atom. But again, you can use whatever you're most comfortable with.

## Downloading the Code ##

#### Forking ####

Click on the button in the top-right corner of this page to "fork" this repository. If you're not logged in yet, you'll be prompted for your username and password. By forking, you'll have your very own copy of the code to play with. You can edit your forked code without worrying about anyone else messing up your code.

![How to fork a repository](http://imgur.com/jjk64oi.png)

The original copy of the code is at http://github.com/ehgoodenough/starjunk, but your copy of the code will be at http://github.com/insert-your-username-here/starjunk. Cool, huh?

#### Cloning ####

Finally you download the code via Git. Open your terminal, and navigate to a directory that will house your code. Git will create a directory named "starjunk" where it will download all the code.

    $ git clone https://github.com/insert-your-username-here/starjunk

Be sure to download your fork of the code, and not a fork that belongs to someone else. If you did that, you'll be writing your code in the wrong place! Be sure to insert your username in the URL.

It shouldn't take long to download all the code. Once it is done, you can test if it worked, by opening ``./source/index.html`` in Chrome.

But what is in index.html? Continue to Exploring and Editing to learn more!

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