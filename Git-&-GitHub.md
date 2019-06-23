On this page : 
* [Links](Git-&-GitHub#links)
* [Getting and creating projects](Git-&-GitHub#getting--creating-projects)
* [Basic Snapshotting](https://github.com/AgP42/LeWagonCS/wiki/Git-&-GitHub#basic-snapshotting)
  * [Update from Github](Git-&-GitHub#update-from-github-every-morning-or-each-known-update)
  * [Merge master on a branch](Git-&-GitHub#merge-an-up-to-date-master-to-local-on-going-branch)
  * [Local working flow](Git-&-GitHub#local-working-flow)
* [Branching & Merging](Git-&-GitHub#branching--merging)
  * [In case of merge conflict](Git-&-GitHub#in-case-of-merge-conflict)
* [Sharing & updating projects](Git-&-GitHub#sharing--updating-projects)
* [Inspection & Comparison](Git-&-GitHub#inspection--comparison)
* [Workflow Repository External](Git-&-GitHub#workflow-repository-ext)
* [Hebergement par Github](Git-&-GitHub#h%C3%A9bergement-par-github)
---

> NEVER WORK ON MASTER

> Always make sure git status is clean before `pull`, `checkout` or `merge`.

## Links
[Git collaboration (second part of the lecture)](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F06-Airbnb-Devise#source)

[cheatsheets git advanced](https://kitt.lewagon.com/knowledge/cheatsheets/git_advanced)

## Getting & Creating Projects

| Command | Description |
| ------- | ----------- |
| `git init` | Initialize a local Git repository (Rails already init the folder) |
| `git clone ssh://git@github.com/[username]/[repository-name].git` | Create a local copy of a remote repository |

Retrieve a project (other teammates), once the project has been pushed on github

All the other teammates, must retrieve the project.
```zsh
git clone git@github.com:username/PROJECT-NAME.git
cd PROJECT-NAME

bundle install
yarn install
rails db:create db:migrate
touch .env
echo '.env*' >> .gitignore # if not already in .gitignore
```

## Basic Snapshotting
### Update from Github (every morning or each known update)
| Command | Description |
| ------- | ----------- |
| `git checkout [branch name]` | Switch to a branch |
| **`git pull`** | Update local repository to the newest commit |
| `bundle install` | Install new gems |
| `yarn install` | Install new npm packages |
| `rails db:migrate` | Migrate the DB if any changes occurs |

### Merge an up-to-date master to local on-going branch
> To have an up-to-date local branch

| Command | Description |
| ------- | ----------- |
| **`git status`** | Check status (MAKE SURE IT IS CLEAN |
| `git checkout [branch name]` | Switch to the on-going branch |
| `git merge master` | Merge master branch into the active branch |

### Local working flow
| Command | Description |
| ------- | ----------- |
| `git checkout -b [branch name]` | Create a new branch and switch to it |
| **`git status`** | Check status |
| `git add [file-name.txt]` | Add a file to the staging area |
| `git rm -r [file-name.txt]` | Remove a file (or folder) |
| `git add -A` or **`git add .`** | Add all new and changed files to the staging area |
| **`git commit -m "[commit message]"`** | Commit changes |
| **`git push origin [branch name]`** | Push a branch to your remote repository |

## Branching & Merging

| Command | Description |
| ------- | ----------- |
| `git branch` | List local branches (the asterisk denotes the current branch) |
| `git branch -a` | List all branches (local and remote) |
| `git branch [branch name]` | Create a new branch, but don't switch to it |
| `git branch -d [branch name]` | Delete a branch |
| `git push origin --delete [branch name]` | Delete a remote branch |
| `git checkout -b [branch name]` | Create a new branch and switch to it |
| `git checkout -b [branch name] origin/[branch name]` | Clone a remote branch and switch to it |
| `git checkout [branch name]` | Switch to a branch |
| `git checkout -` | Switch to the branch last checked out |
| `git checkout -- [file-name.txt]` | Discard changes to a file |
| `git merge [branch name]` | Merge a branch into the active branch |
| `git merge [source branch] [target branch]` | Merge a branch into a target branch |
| `git stash` | Stash changes in a dirty working directory |
| `git stash clear` | Remove all stashed entries |

### In case of merge conflict
> command line : 

* `git status` # ⚠️ ⚠️ ⚠️ Make sure it's clean before proceeding
* `git checkout master`
* `git pull origin master`         # pull the latest changes
* `git checkout unmergeable-branch` # switch back to your branch
* `git merge master`                # merge the new changes from master into your branch

 😱 Conflicts will appear. It's normal!

 👌 Open sublime and solve conflicts (locate them with cmd + shift + f `<<<<<`)

 When solved, we need to finish the merge :

* `git add .`                           # add the files in conflict
* `git commit --no-edit`                # commit using the default commit message
* `git push origin unmergeable-branch`  # push our branch again

> or : solve conflict on github interface !

## Sharing & Updating Projects

| Command | Description |
| ------- | ----------- |
| `git push origin [branch name]` | Push a branch to your remote repository |
| `git push -u origin [branch name]` | Push changes to remote repository (and remember the branch) |
| `git push` | Push changes to remote repository (remembered branch) |
| `git push origin --delete [branch name]` | Delete a remote branch |
| `git pull` | Update local repository to the newest commit |
| `git pull origin [branch name]` | Pull changes from remote repository |
| `git remote add origin ssh://git@github.com/[username]/[repository-name].git` | Add a remote repository |
| `git remote set-url origin ssh://git@github.com/[username]/[repository-name].git` | Set a repository's origin branch to SSH |

## Inspection & Comparison

| Command | Description |
| ------- | ----------- |
| `git log` | View changes |
| `git log --summary` | View changes (detailed) |
| `git diff` | Preview changes between current status and last commit |
| `git diff [source branch] [target branch]` | Preview changes before merging |

## Workflow repository ext
1. Fork le repository ext (via la web interface)
2. cloner en local (git clone xxxxx, lien dans l’interface web)
3. Creer une branche en local
4. faire les modifs qu’on veut puis faire un/des commits
5. faire un push (dans notre fork)
6. faire une pull request (de la branche!) sur le repository externe
7. attendre les commentaires et l’acceptation du merge

## Hébergement par GitHub
* https://agp42.github.io/nom_du_repo


