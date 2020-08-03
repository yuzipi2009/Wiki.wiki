# SCMP Summary

## [1] Create an **Issue** in Gitlab

=> Ticket will have an id. For example 345.

Create a branch by clicking the 'Create Branch' button of your created Issue.

## [2] Prepare Development Branch

Create a branch based on ticket of step [1]

```
git branch -b feature/345_description
or
git branch -b bug/345_description
```

## [3] Select your development branch

Make sure to select the branch created at previous step.
```
git checkout feature/345_description
or
git checkout bug/345_description
```

## [4] Develop

Make any changes necessary for your current spring/feature/bug.

Add any change to the staging area manually by using git add, git mv or git rm.

```
git add <path>
git rm <path>
git mv <old path> <new path>
git checkout <path>     # Restore previous version. CAUTION: You lose all your changes on the <path> file
```

## [5] Commit your changes locally

Either provide a short summary of your changes with the -m option.
If you want to provide more details, create a file like /tmp/blahblahblah_file.txt 
and write your changes there and then give it to git with -F option.

```
git commit  -m 'blah blah blah'
git commit -F /tmp/blahblahblah_file.txt 
```

## [6] Test that your delivery is ok

The minimum required is to make sure it can compile. If not, then go back to step 4.

Eventually you may make some tests (manual, regression, automatic, ....) to make
sure what you are delivering is ok. Indeed, you might have lost some changes between the 
moment of your latest tests and your commits.

## [7] Release your changes to gitlab

Push to origin on your delivery branch

```
git push origin feature/345-my-blah-blah-feature
```
## [8] Create Merge Request 

Use the gitlab interface for this operation.
1. Go into Project. 
2. Select repository view.
3. Select Branch
4. Identify your branch (CAUTION: there are always two: one created by the issue 
and the other one created by you and prefixed with **bug** or **feature**. The latter is
the correct branch to select).
5. Click on the merge request button at the end of your branch line and fill the assignee
and label.


## [9]  Admin Rebase/Merge on Master

The Admin performs the rebase/merge and push the changes back into the master branch
or 
If Admin decline changes (you have to modify something in your deliver. So you can continue 
to work on that same branch to correct and push again).

NOTE: For the latter case, the fact to push again will notify admin of changes. So **NO** need to create  another merge request.

## [10]  Developer pull master

Each Dev should pull from origin / master while being in master.

```
git checkout master
git pull origin master
```

## [11] Loop to step [1]
