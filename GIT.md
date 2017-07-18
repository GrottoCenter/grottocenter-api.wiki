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

![Usecase 1](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/Usecase1.svg)

* Start a new development

To start a new development, you have to create a new branch from the latest version of **rc** (don't forget to update your local copy of **rc**!)

`git branch rc`
`git pull`
`git branch <your_new_branch>`
`git checkout <your_new_branch>`

The name of the branch match the following structure, depending on the kind of development:
- for a feature: **feature/<identifier of the git issue>_<free title>**
- for a fix: **fix/<identifier of the git issue>_<free title>**

On your branch, you are free to manipulate commits as you want (resets, interactive rebase with squashing, push using force option) but don't forget to respect the commit message's structure (LINK).

This is also a good habit to regularly rebase your branch with latest developments pushed on **rc** (see Usecase 2).

![Usecase 2](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/Usecase2.svg)

* During the development

You should rebase regularly your branch with latest developments pushed on **rc**:

`git rebase rc`

That let you keep the control of the impacts of your developments, detecting sooner any conflits.

![Usecase 3](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/Usecase3.svg)

* When a development is completed

When developments are done, rebase your branch with latest developments pushed on **rc** an perform a complete non-regression test.

Once everything is OK, you have to create a pull request using GitHub website or this command:

git pull-request ??????????

On Slack space, on channel rc, add some words about that. You may be contacted by the reviewer before pull is accepted. You can also follow the pull-request state checking tags on the GitHub issue.

If a pull-request is rejected, the reviewer must precisely explain why on a comment of the GitHub issue.

![Usecase 4](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/Usecase4.svg)

* Verse a development on **rc**

Once a reviewer is OK with a development, he pulls it on **rc** branch.

There are 2 ways to do this: 
- **rebase** (for unitary or very simple features)

![Usecase 5](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/Usecase5.svg)

- **merge** (for everything else)

![Usecase 6](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/Usecase6.svg)

As an advice, always try to limit the number of commits on a branch (that can be done with squashing).

And more important, as much as possible, try to limit the number of modified files on a branch. If a development concerns a big amount of files, may be the task should be splitted onto smaller ones.

* Manage fixes on production

To fix a bug on production, the development can be committed directly on **master** branch.

Each commit on **master** must be cherry-picked on **rc**.

![Usecase 7](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/Usecase7.svg)

* Tagging system

When a set of code is pulled on **master**, application can be delivered on production. Latest commit is tagged with a new version number.

This is ratter the same mechanism for release candidates. On **rc**, when a significant set of code is available, a complete test must be performed.
If tests passed to green, a tag is added to indicate a possible release candidate.

![Usecase 8](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/Usecase8.svg)

* Revert a development on **rc** or **master**

Revert a commit is done directly on the concerned branch (**master** or **rc**) using the following command:

`git revert <ID of the commit to revert>`

![Usecase 9](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/usecase9.svg)

* Usage example

Here is a example of a more complex branch structure.

![Example](https://raw.githubusercontent.com/wiki/GrottoCenter/Grottocenter3/images/Example.svg)

(1) TODO
(2)
(3)
(4)
(5)
...   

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