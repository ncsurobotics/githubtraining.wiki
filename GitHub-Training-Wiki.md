Welcome to the githubtraining wiki!

## What is GitHub?
GitHub is a Git repository (a location where data/software can be stored and managed) hosting service. It provides a centralized location where teams can host, access, and share their software with others.

**Git:** free and open-source distributed control-system that tracks changes in source code during software development

**Repository:** a location where data/software can be stored and managed

## Master and Branches
**Master:** The Master Branch is a centralized location where all of the finalized or working code is placed. This is like the final boss in a game and you don’t send anything there unless its code that is ready to go and without permission.

**Branches:** Branches are sections or a centralized location on GitHub where you can make changes to software on your local machine or local repository without introducing any bugs, mistakes, or unconfirmed changes to the master branch or production code.

**Merging:** Merging is when you update the master branch to reflect the branch you made changes to thus “merging” them.

**Branching:** This is duplicating the source code or master branch for yourself. You can then work on your own branch so that any edits you make does not affect the original source code or master branch.

**Working Directory:** This is the directory or folder that you are working in.

**Staging Area:** This is the place where you send all your changes to be committed.

**Local Repository:** The local repository is a copy of the source code you have on your machine. This is the code that you will be working on.

**Remote Repository:** The remote repository is the copy of the source code on GitHub.

![](https://res.cloudinary.com/practicaldev/image/fetch/s--M_fHUEqA--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/128hsgntnsu9bww0y8sz.png)

## Our GitHub
Here is the link to our GitHub repository.
### How to Install Git on Linux

**Step 1:** Check to see if you have git installed already.
	
`$ git --version`

**Step 2:** If it is not, update your system.
	
`$ sudo apt-get update`

**Step 3:** Install Git.
	
`$ sudo apt install git-all`

## How to Install Git on Windows
	Follow the instructions on this article to install Git on Windows.

## How to Clone A Git Repository Using the Browser
Go to GitHub and open the repository you desire to clone.
![GitHub Image 1](https://user-images.githubusercontent.com/47725561/95110424-fcaa8380-070b-11eb-933d-3e3e5f683060.png)

Click the “Code” button.
![GitHub Image 2](https://user-images.githubusercontent.com/47725561/95110439-02a06480-070c-11eb-87aa-3f1d2a42cd0a.png)

Click the clipboard icon to copy the link of the repository.

![GitHub Image 3](https://user-images.githubusercontent.com/47725561/95110448-059b5500-070c-11eb-830e-c45b337cc8e1.png)

Open your terminal and go to a desired directory.
![GitHub Image 4](https://user-images.githubusercontent.com/47725561/95110459-08964580-070c-11eb-84be-535624eb2de0.png)

Type “git clone” into your command line and then paste the github link you copied into the command line.
![GitHub Image 5](https://user-images.githubusercontent.com/47725561/95110465-0b913600-070c-11eb-8494-a2ce5f98ffb4.png)

Hit “enter”.
![GitHub Image 6](https://user-images.githubusercontent.com/47725561/95110468-0d5af980-070c-11eb-9893-116c9ec43bbc.png)

## How to Update Your Local Repo
Go to desired directory.
![GitHub Image 7](https://user-images.githubusercontent.com/47725561/95113369-5c0a9280-0710-11eb-984a-e996a3efe74d.png)

Type in “git init” (only if this is your first time)
![GitHub Image 8](https://user-images.githubusercontent.com/47725561/95113482-85c3b980-0710-11eb-8656-aa8c5e94837d.png)
![GitHub Image 9](https://user-images.githubusercontent.com/47725561/95113715-df2be880-0710-11eb-92e9-067ddde136de.png)

Enter “git pull origin master” into the command line.

![GitHub Image 10](https://user-images.githubusercontent.com/47725561/95113753-ece16e00-0710-11eb-9d49-4d0fc2bccd36.png)

Click “enter”.

![GitHub Image 11](https://user-images.githubusercontent.com/47725561/95113799-fd91e400-0710-11eb-9619-ca184d86ec6b.png)

Try to do this every week or so.

## How to make a new branch
Go to desired repository.
Click the drop down menu next to the number of branches in your repository.
![GitHub Image 12](https://user-images.githubusercontent.com/47725561/95114380-d7207880-0711-11eb-996b-dbe0ae0a342c.png)

Write the name of the new branch you want to create.
![GitHub Image 13](https://user-images.githubusercontent.com/47725561/95114427-f15a5680-0711-11eb-9a0f-1a69989ebd4a.png)
![GitHub Image 14](https://user-images.githubusercontent.com/47725561/95114430-f3241a00-0711-11eb-977e-3fae1b69edce.png)

## How to Make Commits
Make sure that you are on the right working branch by entering “git status”, it should not be master.
![GitHub Image 15](https://user-images.githubusercontent.com/47725561/95114903-a5f47800-0712-11eb-9ba2-0c6433e31cb3.png)

Stage your edits made to a file by entering “git add .”
![GitHub Image 16](https://user-images.githubusercontent.com/47725561/95115003-ccb2ae80-0712-11eb-9bc0-58854ec8a39c.png)

Check if your edits have been staged by entering “git status”. If “changes to be committed:” is there and the files changed are in green you are ready to go.
![GitHub Image 17](https://user-images.githubusercontent.com/47725561/95115084-e81db980-0712-11eb-9266-b0e8c4d2d874.png)

Commit your changes to GitHub by entering ‘git commit -m “sentence describing changes made.”’.

![GitHub Image 18](https://user-images.githubusercontent.com/47725561/95115084-e81db980-0712-11eb-9266-b0e8c4d2d874.png)
![GitHub Image 19](https://user-images.githubusercontent.com/47725561/95115090-eb18aa00-0712-11eb-8ff8-1469396071a2.png)
Then enter “git origin push ”.

![GitHub Image 20](https://user-images.githubusercontent.com/47725561/95115313-421e7f00-0713-11eb-95ac-ea551bcd83da.png)

## How to Make Pull Requests
Go to desired branch.
Go to “Pull Request” tab.
![GitHub Image 21](https://user-images.githubusercontent.com/47725561/95115760-fddfae80-0713-11eb-8036-551bdf8a126a.png)

Click “New Pull Request” Button.
![GitHub Image 22](https://user-images.githubusercontent.com/47725561/95115769-020bcc00-0714-11eb-9031-141bd4395b01.png)

Go to the drop down menu that says “compare” and change the branch form master to whatever branch you desire.
![GitHub Image 23](https://user-images.githubusercontent.com/47725561/95115799-0d5ef780-0714-11eb-80bd-837ca67fc2d3.png)

You should see changes made that you want to make a pull request for. Click “Create Pull Request”.
![GitHub Image 24](https://user-images.githubusercontent.com/47725561/95115811-0fc15180-0714-11eb-9307-6217b8e42549.png)

Add any additional messages and click “Create Pull Request”.
![GitHub Image 25](https://user-images.githubusercontent.com/47725561/95115843-1cde4080-0714-11eb-87b1-d23fa61612e6.png)

Let us know and wait for us to merge to master.
![GitHub Image 26](https://user-images.githubusercontent.com/47725561/95115851-1f409a80-0714-11eb-8f56-e56c55dd8c7d.png)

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
