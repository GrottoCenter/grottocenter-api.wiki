# GIT Configuration
Make sure that your local installation of GIT is setup correctly : 
```bash
git config --global user.name "my-github-username"
git config --global user.email "my@email.com"
git config --global help.autocorrect -1
git config --global color.ui auto
git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
git config --global diff.mnemonicprefix true
git config --global rerere.enabled true
git config --global push.default upstream
git config --global rebase.autosquash true
git config --global rebase.autostash true
git config --global core.autocrlf false
git config --local core.autocrlf false
git config --global pull.rebase true
```

# Workflows

## Just a matter of tree

Here the current usecases that explain how we manage ourcodebase with GIT:

* Basic organization

We are working with 2 branches: **master** and **rc**
**master** contains all tagged production versions
**rc** contains completed developments to include on the next delivery

Once a new version is ready on **rc**, changes are versed into **master** using pull requests.

![Usecase 1](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/usecase1.svg)

* Start a new development

TODO Description

![Usecase 2](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/usecase2.svg)

* When a development is completed

TODO Description

![Usecase 3](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/usecase3.svg)

* Verse a development on **rc** - CASE 1

TODO Description

![Usecase 4](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/usecase4.svg)

* Verse a development on **rc** - CASE 2

TODO Description

![Usecase 5](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/usecase5.svg)

* Verse a development on **rc** - CASE 3

TODO Description

![Usecase 6](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/usecase6.svg)

* Manage fixes on production

TODO Description

![Usecase 7](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/usecase7.svg)

* Tagging system

TODO Description

![Usecase 8](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/usecase8.svg)

* Revert a development on **rc** or **master**

TODO Description

![Usecase 9](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/usecase9.svg)

* Usage example

TODO Description

![Example](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/example.svg)



## Pull Requests and Code Review
_[Pull Request](https://help.github.com/articles/about-pull-requests/) and Code Review in GitHub's Shared Repository Model : ([source](http://codeinthehole.com/writing/pull-requests-and-other-good-practices-for-teams-using-github/))_

> This is the recommended workflow if the fix is not urgent and can wait for a code review

The basic workflow is creating a new branch, making pull requests from this new branch to master, and after your changes are accepted, merging them into master and deleting this temporary branch.

* **Create a new branch :** Say the new branch is called `feature`.
```bash
master> git checkout -b feature`
```
* **Make your changes.**
* **Commit your changes.**
```bash
feature> git add .
feature> git commit
...
```
> You can commit multiple times. It does not quite matter, because these commits can later be squash together or messages can be reworded if needed.

* **Clean up your local commits.**
```bash
feature> git rebase -i master
```
> Move your branch in front of master and allow you to cleanup your commits.
>
> Indeed, you may have done multiple commits that you can merge together into 1 or a smaller number of commit(s) with nice message(s).
>
> For more info about the `interactive rebase` read this : https://help.github.com/articles/interactive-rebase

* **Push your changes.**
```bash
feature> git push origin feature
```
* **Go to the project's GitHub page, and issue a pull request.**

>Make sure you pick `master` as the base branch, and `feature` as the head branch. The `Pull Request` button should be clearly visible on the home page of the project on `Github`.

* **Wait for your changes to be reviewed.**

> When pull request is reviewed, DO NOT use the green `Merge pull request` button. The Pull request will be automatically closed when you delete the branch.

* **(optional) I am asked to revise my changes**

If you are asked to revise your changes, go ahead editing your branch and pushing your new changes.
```bash
# make your changes...
feature> git add ...
feature> git commit
feature> git push
```
Tell the reviewer that you just push new changes!

> GitHub will automatically update the pull request to contain your new changes, so you do not need to issue another pull request.
> When you commit your new changes, you should not use `git commit –amend` because your old commit is already pushed.

* **Update Master with latest changes.**
```bash
feature> git checkout master
master> git pull
master> git checkout feature
```
* **Clean up your history.**
```bash
feature> git rebase master
```
OR (if you did 1 or multiple refactoring commits that need to be merge together to reduce the number of commits)
```bash
feature> git rebase -i master
```
> This command rebases your changes on top of master, so that the later merge to the master branch can be fast-forwarded.

* **Merge your branch into `master`.**
```bash
feature> git rebase master (you should have done it just before but make sure that you did it!)
feature> git checkout master
master> git pull # check that nobody changed origin/master during the rebase.
master> git merge feature
```
* **Push your changes to the master branch**
```bash
master> git push
```
> You may need to git pull –rebase and resolve some conflicts if your local master branch is older than the remote one.

* **Delete the branch you created :** Now that you have pushed your changes to master, you can remove the branch you created.
```bash
# First, delete it from your local repo
master> git branch -D feature
# Second, push the deletion to the remote repo
master> git push origin :feature
```

## Quick-Fix workflow

TODO

## Commit message syntax

### Format of the commit message:

```
<type>(<scope>): <subject>

<body>

<footer>
```

TODO

# FAQ

A visual GIT Reference : http://marklodato.github.io/visual-git-guide/index-en.html

A GIT tutorial: https://www.atlassian.com/git/tutorials/

## Remove all branches in local that have been deleted on github
```bash
git remote prune origin
```