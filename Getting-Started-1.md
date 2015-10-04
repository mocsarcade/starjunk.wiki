The first step is to set up your development environment by installing the tools and downloading the code. If you have any issues, be sure to reach out to me at ehgoodenough@gmail.com.

## Installing ##

Begin by installing NodeJS on your computer. Node is an interpreter for javascript, so instead of running your javascript in the browser, you can also run in natively in a terminal! https://nodejs.org

Make sure you've also installed NPM. That's important.

You'll also need Git, which handles saving and sharing your code. It integrates with Github, so you can push you code here. https://git-scm.com

And if you don't have a plain-text editor yet, now is a good time to install one! You can use whatever you want, but I was always a big fan of Notepad++ on Windows. But nowadays, I recommend Atom, which works on all systems. But again, you can use whatever you're most comfortable with.

## Forking ##

Click on the button in the top-right corner of this page to "fork" this repository. If you're not logged in yet, you'll be prompted for your username and password. By forking, you'll have your very own copy of the code to play with. You can edit your forked code without worrying about anyone else messing up your code.

![How to fork a repository](http://imgur.com/jjk64oi.png)

My copy of the code is here at github.com/ehgoodenough/starjunk, but your copy of the code will be at github.com/insert-username-here/starjunk. How cool is that?

## Downloading ##

Finally you download the code via Git. Open your terminal, and navigate to a directory that will house your code. Git will create a directory named "starjunk" where it will download all the code.

    $ git clone https://github.com/insert-your-username-here/starjunk

Be sure to download your fork of the code, and not a fork that belongs to someone else. If you did that, you'll be writing your code in the wrong place! Be sure to insert your username in the URL.

It shouldn't take long to download all the code. Once it is done, you can test if it worked:

    $ cd starjunk
    $ git status

If you see ``nothing to commit, working directory clean``, then you're good!