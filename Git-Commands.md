## Git Commands

`git clone “link of desired repository”`

This command copies or “clones” the chosen repository to your local machine from the remote repository on GitHub. Make sure to clone the repository in a working directory that is easily remembered.

`git pull origin master`

This command pulls down data from the remote repository to make sure that your local machine is up-to-date. Try to do this weekly.

`git pull “branch_name”`

This command brings a branch down to your local machine.

`git checkout -b “new_branch_name”`

This command makes a new branch. When working on a task or project you want to create a new branch related to want you are working on. This provides you with a place where you can experiment with code without affecting the master branch.

`get checkout “branch_name”`

This command changes your current branch location to your desired branch location.

`git add`

This command adds all changes you have made to your code to the staging area.

`git add “file_name”`

After you are done with your code, you can add the changes you made to a file to the staging area with this command. 

`git commit -m “sentence describing what was done”`

This command sends all changes you sent to the staging area to the remote repository.

`git push “branch_name”`

This command allows you to push the commits you made to your own branch. Specifying the branch name prevents you from accidentally pushing to master, so keep that in mind.

`git status`

This command displays the state of the working directory and the staging area. This lets you know what changes have been recorded or tracked, if any changes have been staged, and if there are any commits waiting to be pushed.

`git log`

This command displays a running record of commits made.

`git help`

If you forget a command, you can use this command to bring up the 21 most common git commands.

`git merge “branch_name”`

Once you are down with making changes to a branch and it is ready to be merged with the master branch you can use this command to update the master branch to reflect those changes. **DO NOT DO THIS WITHOUT PERMISSION**.