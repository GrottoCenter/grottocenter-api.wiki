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


## Git usage on Grottocenter

The basic workflow is creating a new branch, making pull requests from this new branch to master, and after your changes are accepted, merging them into master and deleting this temporary branch.

Notice that production fixes have they own workflow.

The section below will detail some of the most usual usecases you will encounter.



### Basic organization

![Usecase 1](https://rawgit.com/wiki/GrottoCenter/Grottocenter3/images/Usecase1.svg)

We are working with 2 branches: **master** and **rc**.

* **master** contains all tagged production versions.

* **rc** contains completed developments to include on the next delivery.

Once a new version is ready on **rc**, changes are versed into **master** using pull requests.



### Start a new development

![Usecase 2](https://rawgit.com/wiki/GrottoCenter/Grottocenter3/images/Usecase2.svg)

To start a new development, you have to create a new branch from the latest version of **rc** (don't forget to update your local copy of **rc**!)

> This is the recommended workflow if the fix is not urgent and can wait for a code review

The name of the branch match the following structure, depending on the kind of development:
* for a feature: ``**feature/<identifier of the git issue>_<free title>**``
* for a fix: ``**fix/<identifier of the git issue>_<free title>**``

* **Create a new branch :** Say the new branch is called `feature/1_newdev`.

* **Update rc with latest changes.**

```bash
master> git checkout rc
rc> git pull
```

* **Create the new branch.**

```bash
rc> git pull
rc> git checkout -b feature/1_newdev`
```

* **Make your changes.**

* **Commit your changes.**

```bash
feature/1_newdev> git add .
feature/1_newdev> git commit
...
```

> You can commit multiple times. It does not quite matter, because these commits can later be squash together or messages can be reworded if needed.

> Don't forget to respect the commit message's structure (described below on this document).

* **Push your changes on remote repository.**

```bash
feature/1_newdev> git push origin feature/1_newdev
```



### During the development

![Usecase 3](https://rawgit.com/wiki/GrottoCenter/Grottocenter3/images/Usecase3.svg)

You should rebase regularly your branch with latest developments pushed on **rc**:

```bash
feature/1_newdev> git rebase rc
```

That let you keep the control of the impacts of your developments, detecting sooner any conflits.

Keep in mind that on your branch, you are free to manipulate commits as you want (resets, interactive rebase with squashing, push using force option).

This is also a good habit to regularly rebase your branch with latest developments pushed on **rc** (see Usecase 2).

* **Clean up your local commits.**
```bash
feature/1_newdev> git rebase -i rc
```

> Move your branch in front of master and allow you to cleanup your commits.
>
> Indeed, you may have done multiple commits that you can merge together into 1 or a smaller number of commit(s) with nice message(s).
>
> For more info about the `interactive rebase` read this : https://help.github.com/articles/interactive-rebase




### When a development is completed

![Usecase 4](https://rawgit.com/wiki/GrottoCenter/Grottocenter3/images/Usecase4.svg)

When developments are done, rebase your branch with latest developments pushed on **rc** an perform a complete non-regression test:

```bash
feature/1_newdev> git rebase rc
```

Once everything is OK, you have to create a pull request using GitHub website.

* **Go to the project's GitHub page, and issue a pull request.**

>Make sure you pick **rc** as the base branch, and **feature/1_newdev** as the head branch. The `Pull Request` button should be clearly visible on the home page of the project on `Github`.

* **Wait for your changes to be reviewed.**

> When pull request is reviewed, DO NOT use the green `Merge pull request` button. The Pull request will be automatically closed when you delete the branch.

On Slack space, on channel rc, add some words about that. You may be contacted by the reviewer before pull is accepted. You can also follow the pull-request state checking tags on the GitHub issue.

If a pull-request is rejected, the reviewer must precisely explain why on a comment of the GitHub issue.

* **(optional) I am asked to revise my changes**

If you are asked to revise your changes, go ahead editing your branch and pushing your new changes.
```bash
# make your changes...
feature/1_newdev> git add ...
feature/1_newdev> git commit
feature/1_newdev> git push
```

Using Slack, tell the reviewer that you just push new changes!

> GitHub will automatically update the pull request to contain your new changes, so you do not need to issue another pull request.
> When you commit your new changes, you should not use `git commit –amend` because your old commit is already pushed.



### Verse a development on **rc**

Once a reviewer is OK with a development, he pulls it on **rc** branch.

There are 2 ways to do this: 
- **rebase** (for unitary or very simple features)

![Usecase 5](https://rawgit.com/wiki/GrottoCenter/Grottocenter3/images/Usecase5.svg)

- **merge** (for everything else)

![Usecase 6](https://rawgit.com/wiki/GrottoCenter/Grottocenter3/images/Usecase6.svg)

> As far as possible, try to limit the number of modified files on a branch. If a development concerns a big amount of files, may be the task should be splitted onto smaller ones.



### Delete a development branch

Now that you have pushed your changes to **rc**, you have to remove the branch you created.

```bash
# First, delete it from your local repo
rc> git branch -D feature/1_newdev
# Second, push the deletion to the remote repo
rc> git push origin feature/1_newdev
```



### Manage fixes on production

![Usecase 7](https://rawgit.com/wiki/GrottoCenter/Grottocenter3/images/Usecase7.svg)

To fix a bug on production, the development can be committed directly on **master** branch.

Each commit on **master** must also be cherry-picked on **rc**, as **rc** must always be up to date from **master**.



### Tagging system

![Usecase 8](https://rawgit.com/wiki/GrottoCenter/Grottocenter3/images/Usecase8.svg)

When a set of code is pulled on **master**, application can be delivered on production. Latest commit is tagged with a new version number.

This is ratter the same mechanism for release candidates. On **rc**, when a significant set of code is available, a complete test must be performed.

If tests passed to green, a tag is added to indicate a possible release candidate.



### Revert a development on **rc** or **master**

![Usecase 9](https://rawgit.com/wiki/GrottoCenter/Grottocenter3/images/Usecase9.svg)

Revert a commit is done directly on the concerned branch (**master** or **rc**) using the following command:

```bash
git revert <ID of the commit to revert>
```

### Useful GIT commands

## Remove all branches in local that have been deleted on github

```bash
git remote prune origin
```


## Commit message syntax

### Format of the commit message:

```
<type>(<scope>): <subject>

<body>

<footer>
```

TODO

# FAQ


# To learn more on the web

A visual GIT Reference : http://marklodato.github.io/visual-git-guide/index-en.html

A GIT tutorial: https://www.atlassian.com/git/tutorials/

_[Pull Request](https://help.github.com/articles/about-pull-requests/) and Code Review in GitHub's Shared Repository Model : ([source](http://codeinthehole.com/writing/pull-requests-and-other-good-practices-for-teams-using-github/))_
