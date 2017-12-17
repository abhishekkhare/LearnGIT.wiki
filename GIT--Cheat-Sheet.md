- **Set Git default editor**

git config --global core.editor emacs

- **List Git Settings**

git config --list

- **Get help on GIT**

git help <verb>

- **Get the status of the current repository**

$ git status

- **To begin tracking a new file**

$ git add <file>

- **Get the compact status of the current repository - New files that aren’t tracked have a ?? next to them, new files that have been added to the staging area have an A, modified files have an M and so on.**

$ git status –s or  git status –short

- **Command compares what is in your working directory with what is in your staging area. The result tells you the changes you’ve made that you haven’t yet staged**

$ git diff

- **If you want to see what you’ve staged that will go into your next commit**

 $ git diff –staged or git diff –cached

- **Committing a staged file with message**

$git commit or git commit -m “<Message>”

- **Adding the -a option to the git commit command makes Git automatically stage every file that is already tracked before doing the commit, letting you skip the git add part**

$ git commit -a -m '<Massage>'


- **To remove a file from Git, you have to remove it from your tracked files (more accurately, remove it from your staging area) and then commit. The git rm command does that, and also removes the file from your working directory so you don’t see it as an untracked file the next time around.**

$ git rm <filename>

- **The next time you commit, the file will be gone and no longer tracked. If you modified the file and added it to the index already, you must force the removal with the -f option. This is a safety feature to prevent accidental removal of data that hasn’t yet been recorded in a snapshot and that can’t be recovered from Git. Another useful thing you may want to do is to keep the file in your working tree but remove it from your staging area. In other words, you may want to keep the file on your hard drive but not have Git track it anymore. This is particularly useful if you forgot to add something to your  .gitignore file and accidentally staged it, like a large log file or a bunch of .a compiled files. To do this, use the --cached option.**

$ git rm --cached <file name>

- **Renaming a file**

$ git mv <Old File Name> <New File Name>

- **Show History**

$ git log

- **This option displays the same information but with a diff directly following each entry. This is very helpful for code review or to quickly browse what happened during a series of commits that a collaborator has added.**

$ git log -p -2

- **shows some abbreviated stats for each commit. As you can see, the --stat option prints below each commit entry a list of modified files, how many files were changed, and how many lines in those files were added and removed. It also puts a summary of the information at the end.**

$ git log –stat

- **Limiting log Output**

$ git log --since=2.weeks

- **Another really helpful filter is the -S option which takes a string and only shows the commits that introduced a change to the code that added or removed that string. For instance, if you wanted to find the last commit that added or removed a reference to a specific function,**

$ git log -Sfunction_name

- **This command takes your staging area and uses it for the commit. If you’ve made no changes since your last commit (for instance, you run this command immediately after your previous commit), then your snapshot will look exactly the same, and all you’ll change is your commit message. The same commit-message editor fires up, but it already contains the message of your previous commit. You can edit the message the same as always, but it overwrites your previous commit.**

$ git commit -m 'initial commit'
$ git add forgotten_file
$ git commit --amend

- **Unstaging a Staged File**
$ git reset HEAD CONTRIBUTING.md

- **Unmodifying a Modified File**
$ git checkout -- CONTRIBUTING.md

$ git clone https://github.com/schacon/ticgit
$ git remote -v


- **Switching Branches**
$ git checkout testing
$ git checkout master
$ git checkout -b iss53 – This is a short hand for ‘git branch iss53’ + ‘git checkout iss53’

- **Deleting a branch.**
git branch -d hotfix

- **The log command that showsyou where the branch pointers are pointing.**
git log --oneline –decorate
git log --oneline --decorate --graph --all
