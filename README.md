# How to use Git

In order to get a repository from your computer onto github, you have to do a few things

1. first intialize git on your local machine with -git init
2. check status of untracked changes using -git status
3. add the new changes or folders using -git add . for all changes, or -git add "file name" for certain files.
 - Note: You can also skip git add if it is a modified file, not a new file, by using the command git commit -am "test"
4. commit the change using -git commit -m "text". The -m is the title of the change. you add another -m to add description as well.

Now, that establishes git on our local machine, however, we still need to get it into our github account. To do this, we first create a github repo with the same name, or different, doesn't matter. Then we do the following.

1. add the remote git https by copying the https address off the new github repository and using this in terminal git remote add oigin "the url"
2. then check the status of the git commits with git status to see if the files you want in github are ready
3. git push origin master to push changes to github. You can also do git push -u origin master to make it always default to push to master. Then you just have to type git push

## Adding a feature branch

Feature branches are alternative git save paths that allow you to minipulate or make changes to the code without messing with the master branch on github. This is useful because you can add features that may break your app without actually pushing it to production.

To test what branch you are in 
- git branch

To switch to another branch

- git checkout "branch name"

To add a new branch

- git checkout -b feature (give it a good title and or add ticket number or something)

To switch between braches,again, use the command above

Then, git add to branch by 
- git add .
- git commit -m "text" -m "text"

To push to branch
git push origin "the branch name"

## If I make a mistake and push when I dont want, or merge when I dont want

SHIT