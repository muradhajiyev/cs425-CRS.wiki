Dear Team,

We have 2 main branches: **master** and **release1**. Master branch - is designed to push the last working solution after the release1 branch is ready.
I made master and release1 branches PROTECTED - means you cannot push to that repositories directly. 

**So, How can we push our solutions?**

1. You should choose a TASK that you want to work on from the ISSUES section.
2. Each task name starts with a work TASK #(Number). 
3. After choosing a TASK, you should create a branch name with the TASK name. For example: TASK1 - issue.  branch name: TASK1
4. You may work on this branch. After finished your solution.
*    a. Commit your changes
*    b. Pull changes from release1 to your branch that you are working on. for example: git pull origin release1
*    c. If there is any conflict, solve it, and commit it.
*    d. Now you can push your solution to the remote TASK1 branch.
*    e. Finally, you can create a pull request to release1 branch to be merged. Your request will be reviewed and merged.

5. After finished release1 branch, we will merge it with master branch. it will be final solution.