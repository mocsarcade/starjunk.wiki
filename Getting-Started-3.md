# Contributing and Collaborating #

## Committing ##

After you have made a change to your code, you need to commit it to Git. This is like archiving your changes, which can then be uploaded to GitHub. You should commit often!

To see what you've changed:

    $ git status

To add that change to your commit:

    $ git add ./path/to/file/changed

To commit all your changes:

    $ git commit -m "Changed the index to add my name."

You can type whatever you want after the ``-m``; this is the commit message, and it is bundled with your changes. Think of it like the subject line of an email. Make sure not to make your commit messages too long!

If this is your first time using git, you may be asked to configure your local profile for git. You'll also want to configure your pushing style. More on that later.

You can learn more about git here. [insert link to git book]

## Pushing ##

So you've commited it to Git, but now we can push your changes from Git (locally on your machine) to Github (shared on the internet).

     $ git push -u origin master

You may be prompted to provide your username and password for Github.

This will push it to your fork of the code.

## Pull Request ##

So you've pushed the code to your repository, but now you want to share it with everyone else, right? You want to combine your changes with everyone else's changes. You can do this by pulling the code from your repository to the "upstream" repository. (Which is this repository you're reading the wiki on!) This is where all the code is combined together!

But we have a rule: You are not allowed to pull your own code into the "upstream" repository.

So instead, you make a request to have your code pulled! Go to your repository, and hit the green pull request button. [insert picture] Describe your changes, give it a meaningful title, and submit your request!

If your request cannot be merged (your changes contradict the changes of someone else), you'll need to fix them and re-commit. Which isn't as hard as it sounds. Regardless, once your code is under a pull request, the others on the team can give it a code review, and leave comments, and look through what code you changed. If it looks good, they'll merge it!!

May I also suggest a Github Selfie? https://github.com/thieman/github-selfies