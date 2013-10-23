Git setup, and useful tidbits
=============================
First, let's setup your git identity:

    git config --global user.name "YOUR NAME"
    git config --global user.email "YOUR EMAIL ADDRESS. Use whatever email you want."

Now, to add **color** to the output of your git commands:

    git config --global color.ui auto

Finally, to add a very useful alias to visualize your git history:

    git config --global alias.lg "log --graph --branches --all --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative"

This will add the useful alias `git lg` to visualize your git history:

![lg](https://dl.dropboxusercontent.com/u/24335954/bootcamp-images/branches.png)

Scavenger Hunt
==============
TODO