git -> version control system. to record and maintain code some metrics it will control is author, code, date, version of code etc.

GitHub -> scm source code manager it also uses git to do its functionalities.

git -> CLI , GitHub -> GUI and CI/CD pipeline automation

Difference bw filesystem and version control system -> in fs we cannot rollback to a prev version but vcs allows us to do so even if the file is deleted.

git init-> initialize an empty git repository

git status -> display which branch we are on and commits history

Three stages -> untracked, staged and tracked.

without git add if we make files inside the git folder they will be untracked.

git add filename -> add the file to staged state

git add . -> stages all the files

git config --global user.email "you@example.com"
git config --global user.name "your name"

git needs these two pieces of info to make a commit so run these beforehand

git commit -m "message"

once commited files are in tracked stage

git restore filename -> to restore a previously commited file

never commit an ai token or password in git as GitHub does not accept that and will error

clone -> GitHub copied to local
fork -> GitHub copied to GitHub

git pull origin main -> if some changes are done to the GitHub repo then using these cmd we can keep local up to date

git branch -> show all the branches

git branch name -> creates a new branch with name name.

git switch name -> switches to the name branch

git checkout -b name -> create a branch and switch to it


all the branches maintain their own versions of code.

production has 3 branches main which is the final one, staging branch where testing is done and another is the dev branch where dev is done.


git push origin branch -> push the current branch to the GitHub repo at origin.

GitHub allows you to crete a pr and then it can be merged by the repo owner.

difference bw fetch and pull -> fetch will bring all branches from remote to your local.

git pull branch_remote branch_local -> here only this remote_branch will be pulled into your local_branch and updates accordingly.

you can create your own hooks in git to serve some function

.git/hooks -> write your hook files here

example -> pre-commit hook which will check for code syntax error and such

for python flake8 is a tool which is used to check code validity

pre-commit file will be a shellscript file 

files=$(git diff --cached --name-only --diff-filter=ACM | grep '\.py$')

flake8 $files

this will check for python files present in commit and will not commit if there is some syntax error in any of them


