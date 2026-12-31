# How to use Git

In order to get a repository from your computer onto github, you have to do a few things

1. first intialize git on your local machine with -git init
2. check status of untracked changes using -git status
3. add the new changes or folders using -git add . for all changes, or -git add "file name" for certain files.
4. commit the change using -git commit -m "text". The -m is the title of the change. you add another -m to add description as well.

Now, that establishes git on our local machine, however, we still need to get it into our github account. To do this, we first create a github repo with the same name, or different, doesn't matter. Then we do the following.

1. add the remote git https by copying the https address off the new github repository and using this in terminal git remote add oigin "the url"
2. then check the status of the git commits with git status to see if the files you want in github are ready
3. git push origin master to push changes to github. You can also do git push -u origin master to make it always default to push to master. Then you just have to type git push


