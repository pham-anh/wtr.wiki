### Overview

* Git is a Distributed Version Control System ([DVCS](https://en.wikipedia.org/wiki/Distributed_version_control))
* You can work remotely with a remote git repository _(like the way you work with Subversion)_
* Or you can work locally (e.g. in your PC) with a local git repository _(this is very different from Subversion)_

Now I will share to you what I know about **Locally working with GIT** by using Git's Command Line Interface

### Preparation

1. Start your git command line interface
2. Create a directory (or you can use an available directory if you like). Here I create a new directory name `local_git`

 `$ mkdir local_git`

From now on I will call this directory `working directory`

3. Change directory to the working directory

 `$ cd local_git/`

### You will need to remember these things

1. Always read and make sure you understand the output of every command you run
2. If there is a command that you don't understand, you can use `--help` option to ask git about that command

 e.g. `git branch --help`


### Let's begin working locally with git as simple as possible

1. Firstly, you need to change the working directory into a git repository (also called **initialize a git repo**)

 `$ git init`
> You will see some output like: `Initialized empty Git repository in C:/xampp/htdocs/local_git/.git/`

 * Now you have got a local git repository which is ready to control your code's versions in your PC
 * Your local repository has a default `branch` named `master`
 * When the local repository is initialized, you will be switched to that branch: `/c/xampp/htdocs/local_git (master)`


2. Create a new file in the working directory

 `$ vi work_locally.txt`

3. Check the status of your local repository (also called `see untrack files`

 `$ git status`

  > `On branch master`   
    `Initial commit`  
 `Untracked files:`  
    `(use "git add <file>..." to include in what will be committed)`  
          `work_locally.txt`  
 `nothing added to commit but untracked files present (use "git add" to track)`

4. Stage (add) the file to make git know that you want to commit the file

 `$ git add work_locally.txt`

 > `On branch master`   
`Changes to be committed:`   
  `(use "git reset HEAD <file>..." to unstage)`   
        `new file:   work_locally.txt`    



