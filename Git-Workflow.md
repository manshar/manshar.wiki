In this page, you will find some useful Git practices we all should follow, starting from forking the repository, to commit messages and submitting pull requests. 

In this page:

 - [From the very beginning](#from-the-very-beginning) 
 - [Notes on writing a good commit message](#write-a-good-commit-message) 
 - [Submitting Pull Requests](#submitting-pull-requests) 
 - [Notes on cleaning your history](#clean-up-your-history)

####From the very beginning...
After [preparing your environment](https://github.com/manshar/manshar/wiki/Preparing-The-Environment), forking Manshar to your own account, and [cloning the project](https://github.com/manshar/manshar/wiki/Preparing-The-Environment#fork-manshar) to your local machine, make sure to add the main repo as upstream as follows:
``` sh 
git remote add upstream https://github.com/manshar/manshar.git
```

Now, [choose a task](https://www.pivotaltracker.com/n/projects/985678) to work on. To make it easy for us merging your pull request, please read the following lines carefully.

####Always work on a branch
[Branches are made to make our life easier](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)! It also makes it easy for multiple developers to work on a particular feature without disturbing the main codebase. Also it means the `master` branch will never contain broken code. So, whenever working on a new feature, or fixing an issue, make sure to do that in a separate branch.

###Write a good commit message
[commit messages](http://who-t.blogspot.de/2009/12/on-commit-messages.html) serve at many purposes, like speeding up the reviewing process, and helping other developers understand why the change you made is necessary, or how does it address the issue.

We will use the commit message structure [Git uses](http://git-scm.com/book/ch5-2.html):

 - Start the commit message with a single line that’s no more than about 50 characters and that describes the changeset concisely. This line is what will appear in the change log.
 - Leave a blank line.
 - A link to the task you're working on or a reference to the issue you're solving.
 - Explain in more details what you've accomplished? why is it necessary? And what side effects does this change have? You can use bullet points in your description.

It’s also a good idea to use the imperative present tense in these messages. In other words, use commands. Instead of “I added tests for” or “Adding tests for” use “Add tests for”.

Example of a good commit message:
```sh
Short (50 chars or less) summary of changes

Story: https://www.pivotaltracker.com/n/projects/985678/stories/#####

More detailed explanatory text, if necessary.  Wrap it to
about 72 characters or so.  In some contexts, the first
line is treated as the subject of an email and the rest of
the text as the body.  The blank line separating the
summary from the body is critical (unless you omit the body
entirely); tools like rebase can get confused if you run
the two together.

Further paragraphs come after blank lines.

  - Bullet points are okay, too

  - Typically a hyphen or asterisk is used for the bullet,
    preceded by a single space, with blank lines in
    between, but conventions vary here
```


####Check that your code passes the tests 
Before submitting a pull request, make sure that your work passes the existing tests. Read how to run the tests [here](https://github.com/manshar/manshar/wiki/Running-the-app#run-tests).


##Submitting Pull Requests
So, you forked the project, cloned it to your local workspace, picked up a task, created a new branch,  and [added a new feature to Manshar](https://github.com/manshar/manshar/wiki/Adding-a-feature-to-Manshar) and your code is ready to go! That's awesome! a couple of steps are only remaining...

###Clean-up your history
It's a good Git practice to divide your work into small commits, this makes it much easier to figure out where bugs came from and if necessary, to roll back changes with minimal impact on your code. However, when it came to committing to the “official” project history, you should deliver a [clean commit history](https://www.reviewboard.org/docs/codebase/dev/git/clean-commits/#what-is-a-clean-history).  This gives you the opportunity to squash insignificant commits, delete obsolete ones, and of course, will help us keep the project history clean. So, make sure to deliver your work in a single commit unless you have good reason to keep more than one. 

How to that? Simple! Just `rebase` your work to the first commit you did:

Run the following command to see how many commits there are on your branch.
```sh
git log --oneline master..branch-name | wc -l
```

Then run:
```sh
git rebase -i HEAD~#
```
where # is the number of commits you have done on your branch.

###Submit!
Look at this clean history and this [well-styled](https://github.com/manshar/manshar/wiki/Style-Guide) code! Awesome! Let's first sync the repository with the latest updates from upstream.

```sh
git checkout master

git pull upstream master
```
Then rebase your branch/changes on top of master:
```sh
git checkout branch-name

git rebase master
```
And finally push your work to your fork:
```sh
git push -u origin branch-name
```

Now, let's head up to the fork and submit a well-described PR with some details about the changes or any additional information.