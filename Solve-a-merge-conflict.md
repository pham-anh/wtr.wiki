### Some things to keep in mind

* This merge-solving should NOT good because you skip `code-review` before a merge
* This is just what I know

**Instead of using your time to solve a conflict, use it to prevent a potential conflict**

### We are facing with...

* We have 2 remote branches: `feature-1-a` and `feature-1-b` :smile: 
* We need to merge them together to make `feature-1` :laughing: 
* But OMG, they conflict with each other :sob: :angry: :disappointed: (so emotional!!!)

### One way we can try...

1. Clone the project to another place (to separate them with the one you are working)

2. Checkout the remote `feature-1-a` and `feature-1-b` to create 2 local branches   
 e.g: `feature-1-a` and `feature-1-b`  

3. You will need a branch to contain the merged code of these 2 branches.    
 _You need to decide what will be this branch, such as:_
 * _What name is it?_
 * _Where is it branched from?_
 * _Whatever..._   
 Here I call this branch `merge-branch`

5. Some notes: 
 * We will use git command line (because I don't know other method)  
 * We will merge `feature-1-a` and `feature-1-b` in our local git repository
 * We will merge them into `merge-branch`
 * After merging, we will push `merge-branch` to a remote branch of the project

6. We will merge `feature-1-a` first

 1. Check out `feature-1-a`   
```git checkout feature-1-a```
 2. Check its log   
```git log```   
_You should check the log before you merge and after you merge a branch to make sure there are no merging mistakes_
 3. Check out `merge-branch`   
```git checkout merge-branch```   
 4. Merge `feature-1-a` into `merge-branch`   
```git merge feature-1-a```   
(Actually, this command is to merge `feature-1-a` into the branch you are on, here it is `merge-branch`)
 5. The conflict should not occur here. If it occur, you should re-check **where did you branch the `merge-branch`?**
 6. Check the log `merge-branch` (your current branch). It should contain the log you see in `feature-1-a` branch
 7. Merging `feature-1-a` into `merge-branch` is completed

7. We will merge `feature-1-b` into `merge-branch` 
 1. Check out `feature-1-b`   
```git checkout feature-1-b```
 2. Check its log   
```git log```   
_You should check the log before you merge and after you merge a branch to make sure there are no merging mistakes_
 3. Check out `merge-branch`   
```git checkout merge-branch```
 4. Merge `feature-1-b` into `merge-branch`   
```git merge feature-1-b```   
_(Actually, this command is to merge `feature-1-b` into the branch you are on, here it is `merge-branch`)_
 5. The conflict will occur here. And you will see some output on the command line, telling you which files contain the conflicts. You need to remember these files.

8. Now we will solve the conflicts
 1. Open the conflict file
 2. Find the conflict content. The conflict content is wrapped between `<<<<<` and `>>>>>>`
 3. Decide what you keep and what to remove among the conflicts. **Remember to discuss with your co-worker**
 4. Save the file

9. After you solve all the conflicts, you will need to make a commit to the local repository.   
 _Maybe you can do this by using Git Client Software. But if you want to do by command line, here are some steps you need to do (please google for the command line's syntax)_
 1. Check the status of your working files in the local branch
 2. Stage the file you need to commit
 3. Commit those files with a commit message

10. Now the conflict-solving is completed. You need to check the log of the `merge-branch` to make sure everything is going well   
```git log```   
 * _It should contain the log you see in `feature-1-b` branch_

11. Then, you push the `merge-branch` to **an appropriate branch on your remote repository**

12. _**Finally but IMPORTANT: You need to create a pull request/ merge request to review and merge this code to the main branch**_

---

_(Bài viết thể hiện ý kiến chủ quan của tác giả. And this is some kind of time-wasting. Make sure you will not do this when you write every line of your code)_ :dizzy_face:
