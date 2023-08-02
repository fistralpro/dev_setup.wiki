# First time Install Setup

(download and install git)[https://git-scm.com/downloads]

In terminal set the the globals  
```
git config --global user.name "fistralpro"  
git config --global user.email "fistralpro@example.com"
git config --global core.autocrlf input
```
we use input as autocrlf as we don't care about windows crlf - we work in wsl2 and linux -> any windows tools will need to respect that

In terminal  
`git init my-project-name`  


## Working on a Repo
__get the code__ (assume default branch is main)
```
git clone git@github.com:repo/project.git
cd project
```  
or, __update current code__
```
cd leetcode-solutions
git checkout main
git pull
```

__create a feature branch and push it back for visibility__ (example branch feature/description)
```
git branch feature/description
git push origin feature/description
```

__do some code and commit your changes locally__ (we'll add all new files with .)
```
git add .
git commit -m "my description of work done"
```

__push your changes to the remote__
```
git push origin feature/description
```

On successful testing they will be merged to main and then main tagged.  The branch will then be deleted.
It is recommended you then pull down that change and delete your local branch.  
__see which branches have been deleted__
```
git fetch -p
```
__now lets delete our feature/description branch that is still local__
```
git branch -d feature/description
```

### Cheatsheet
Show branches (q to quit)
``` 
//remote
git branch -r 
//local (no actual need for -l)
git branch 
//all
git branch -a
// details (use any flags - here we use remote)
git show-branch -r
```

Switch to branch
```
git pull
git checkout -b {local name} origin/{remote name}
git checkout -b chapter6begin origin/chapter6begin
```
