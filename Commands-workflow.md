# workflow local to github

**working dir** =add=> **index (stage)** =commit=> **HEAD** =push=> **github**

## Add
Add moves the changes from **working dir** to **index**.
* git add [filename]
* git add *

## Commit
Commit moves the changes from **index** to **HEAD**.
* git commit -m "commit message"

## Push
Push moves the changes from **HEAD** to **github**.
* git push origin [branchname]

## Diff
* git diff [from branchname] [to branchname]

## Status
* git status

# workflow github to local

**working dir** <=merge= **index (stage)** <=fetch= **HEAD** <=pull= **github**

## Pull
* git pull

## Fetch
* 

## Merge
* git merge
* git merge [branchname]

# undo
Overwrite work dir with HEAD. Commited index does not change. 
* git checkout -- [filename]

Undo everything:
1. git fetch origin
2. git reset --hard origin/master