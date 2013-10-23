Prerequisites
=============
* Make sure you've done our [Github forking exercise](Exercise-Github-forking)
* Make sure you've done our [Committing and pushing exercise](Exercise-Committing-and-Pushing)
* Make sure you've done our [Resolving merge conflicts exercise](Exercise-Resolving-Merge-Conflicts)

Exercise
========
Often you might have committed something, pushed it, and then realized "crap! I actually don’t want that".

As an example, one of the CS61 TFs is offended by commit `4b40046 ("Adding aliases")`. Run `git show 4b40046` to see the changes:

![revert diff](https://dl.dropboxusercontent.com/u/24335954/bootcamp-images/revert_diff.png)

Your task is to figure out how to revert commit `4b40046`. **Use Google.** Your end result if you run `git lg` should look like this:

![revert history](https://dl.dropboxusercontent.com/u/24335954/bootcamp-images/revert_history.png)

And the contents of `names.txt` should look like this:

![revert cat](https://dl.dropboxusercontent.com/u/24335954/bootcamp-images/revert_cat.png)

Once you've finished, push your changes! `git push origin master`

Finish Bootcamp
===============
Go back to the [main page](Home).