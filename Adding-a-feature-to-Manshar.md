***Make sure you assign yourself or ask to be assigned the task of implementing the feature of your choice first before starting to code. You can find the full list of features and bugs on our [issue tracker](https://www.pivotaltracker.com/n/projects/985678)***

## Stay in sync your git repository for Manshar

We recommend you to add `manshar/manshar` as upstream

```sh
git remote add upstream https://github.com/manshar/manshar.git

git fetch upstream

git merge upstream/master
```

## HowTo add a feature to Manshar

**Make sure to follow the instructions in the [Git Workflow](https://github.com/manshar/manshar/wiki/Git-Workflow) page.**

Let's say you want to contribute to XYZ feature, for your local repository create a branch for this feature

```sh
# you are on master

git branch xyz

git checkout xyz
```

After implementing the feature and its test cases, push it to your github account

If your edits touch the web-client code, make sure to also run ```gulp build:production``` to build the web-client. And make sure
it builds successfully without errors or jshints warnings (try to fix jshints warnings).


```sh
git add .

git commit -m "feature XYZ"

git push origin xyz
```

Then open a pull request so we get notified for the feature you've implemented.