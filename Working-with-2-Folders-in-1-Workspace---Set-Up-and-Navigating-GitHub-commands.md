After several days and many failed attempts, I discovered the following process which enabled me to work with both the frontend directory and the backend directory in one workspace (parent directory or folder). I followed the steps in git-scm.com and I was able to clone copies of each repository. 
**I began with a fresh start by moving where I stored my Git projects from my root to my C:/. I created my project directory within my Git-Projects directory via GitBash.

Create your project directory. I named mine pawdyguard-Rescue (the parent directory in this project). I then cloned the first repo (the backend).
$ mkdir pawdyguard-Rescue
$ cd pawdyguard-Rescue
$ git clone https://github.com/bethel-school-of-technology/1-831pawdyguard-Rescue-Backend.git backend

// backend    <--> This is the name (I chose) for newly created sub-directory containing the latest version of the repo

To check my successful cloning...
$ cd backend
$ git status    <--> git returned the message: "On dev branch" "Your branch is up to date with the 'origin/dev'" "nothing to commit, working tree clean"

I followed the steps to clone the second repo.
$ cd ..
// back up 1 directory to pawdyguard-Rescue
$ git clone https://github.com/bethel-school-of-technology/1-831pawdyguard-Rescue-Frontend.git frontend
// frontend   <--> name of newly created sub-directory

$ cd ..
// back up in directory pawdyguard-Rescue
$ code .
// VSC code opens in pawdyguard-Rescue directory with both repos; each is a subdirectory

I open two terminals in VSC. I run the backend in one and the frontend in the other. Check the prompt to see where you are; you may have to change directory to get to the parent directory (pawdyguard-Rescue) and then into either of the subdirectories.
In first terminal, I run
> cd backend
> npm run start:serve

In second terminal, I run
> cd backend
> ng serve 

You can now write code in both the frontend and backend. When you are ready to push your work up to the repos, save your work and follow these steps.
Close the parent folder (not VSC). You will work in the sub-folders, one at a time.
Open one of the two sub-folders. Open folder (click File, Open Folder) and double click to open pawdyguard-Rescue (parent directory) and select either the frontend or backend folder.
In the terminal, run the following commands
> git status   <--> It identifies the branch. ("On branch dev" "Your branch is up to date with 'origin/dev'" "nothing to commit, working tree clean")
> git checkout -b newBranchName   <--> this creates the new branch
> git add .
> git commit -m "description of the work"
> git checkout dev
> git pull  <--> if you are up to date, you don't need to run this step, but it does NOT hurt to run it
> git checkout newBranchName
> git merge  <-->I get an error message, "fatal: ..." keep going
> git push -u origin newBranchName

Go to the github repo and create a pull request. if there are no conflicts you can merge it with the Dev
Final steps: go back to VSC and run the following
> git checkout dev
> git pull
This sets you up for success for the next push up to the repo.

Now, close the folder and open the other folder if it has changes that must be pushed up to the other repo.
follow the same steps.

If you forget the last two steps, or if you find yourself in a branch and you don't want to save your changes there, use the 'stash' command.
> git status   <--> "On oldWrongBranch"  DANG! I don't want to commit here and I don't want to lose my changes.
> git stash   <--> "saved working directory and index state...."
> git status  <--> "working directory is clean"
> git stash branch newBranch  <--> switched to newBranch
> git stash apply
> git add .
> git commit -m "message description"
git checkout dev
git pull
git checkout newBranch
git merge
git push -u origin newBranch

I hope this is clear; Git and I are now fast friends.




