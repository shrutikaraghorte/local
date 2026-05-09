## Git 
-Git is a version control system.

-is a tool that help to track changes in code 

free and open source,fast and scalable.

### used
1. Track the code 
2. collaborate

# GitHub
Website that allows developers to store and manage their code using Git.


### commit=
commite means changes.

### clone-
 cloning a repository on our local machine
    git clone<-somelink->
#### status-
display the state of the clone git status
#### Add $ Commit
-Add new or changed file in your working directory to the git staging area.
-commmit it is record the changes.
#### push 
upload local repo content to remote repo 
- git push origin main
```
proces of push the code
```

## Init Command
init-usde to create a new git repo
- git init

git remote add origin<link>

git remote-v (to verify remote)

git branch (to cheack branch)

git branch-m main (to rename branch)

git push prigin main

## Branch commands
-git branch (to cheack branch)

-git branch -m main (rename branch)

-git checkout<-branch name> (to navigate)

-git cheack-b<new branch name>(to create new branch)

-git branch-d<branch name> (to delete branch)

### Merging code
way1

-git diff<branch name> (to compare commit ,branches,file,and more)

-git merge<branch name>(to merge2branches)

way2
using gitHub
-create a Pull Request
-git pull origin main

### Undoing Changes

case1 staged changes
- gitreset<file name>

-git reset

case2 =commit changes(for one commit)
- git reset HEAD~1S

case = commit changes(for many commits)
- git reset<-commit hash->
- git reset--haed<-commit hash-S>

