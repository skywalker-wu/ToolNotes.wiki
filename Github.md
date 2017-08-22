    
    git pull --all

### Undo
    git reset --hard HEAD
    git reset HEAD file.txt (Unstage)
    git checkout -- file.txt (Undo)

### Current changes
    git status

### Checkout remote branch
    git branch local_branch origin/remote_branch 
    git checkout local_branch

### Create remote branch
    git push -u origin \<local-branch\>:\<remote-branch\>