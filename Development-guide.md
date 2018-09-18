# Development guide

## Git configuration

Make sure that your local installation of GIT is setup correctly: 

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

## Quick overview on process

- All features commit must be done on a specific local branch. (Only urgent bug fix should be done directly on `master`)

- `git rebase -i` need to be used to group multiple "work in progress" commits into a single commit.

- When the feature is ready you need to create a `pull request` on Github (https://github.com/GrottoCenter/Grottocenter3/pulls) : Let base: master and compare: the branch

- After the code review (which can include follow-up commits), the branch can be merged on master with button "Merge pull request"
In most cases, change the "Merge pull request" to "Rebase and merge" using the arrow on the right of the green button

- Don't forget to remove the remote branch after the merge

## Git usage

For more information about Git usage on this prohject, read [dtailled Git sage](https://github.com/GrottoCenter/Grottocenter3/wiki/Detailled-Git-usage)

## IDE configuration

Atom Editor is used for developments

Following Atom modules should be installed :

#### Recommanded modules :

```bash
apm install react
apm install atom-react-autocomplete
```

#### Required modules :

```bash
apm install editorconfig
apm install linter
apm install linter-eslint
apm install atom-beautify
apm install linter-lesshint
```

For atom-beautify, on settings, activate "Beautify on save" for JS, JSX, HTML and CSS
