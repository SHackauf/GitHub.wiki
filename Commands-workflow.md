# General workflow informations

==> **working dir** =add=> **index (stage)** =commit=> **HEAD** =push=> **github**

<== **working dir** <=merge= **index (stage)** <=fetch= **HEAD** <=pull= **github**

# Add
Add moves the changes from **working dir** to **index**.
* git add [filename]
* git add *

# Commit
Commit moves the changes from **index** to **HEAD**.
* git commit -m "commit message"

# Push
Push moves the changes from **HEAD** to **github**.
* git push origin [branchname]

# Pull
* git pull

# Fetch
* 

# Merge
* git merge
* git merge [branchname]

# Diff
* git diff [from branchname] [to branchname]