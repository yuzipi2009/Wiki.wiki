# How to release/rebase

## NOTE:
In case something wrong happens and I want to recover the original state
prior to the rebase, below command will reset at the exact same state as 
it is at the origin.
```
git reset --hard origin/master 
```
## [0] Make sure master is up to date
```
git checkout master
git pull origin master
```

## [1]  Fetch delivered branch to merge/rebase

Update the local git repository with delivered branches.
 git rebase master
```
git fetch origin
```

## [2] Select Branch
Make sure to select one of the delivered branches.
```
git checkout feature/kidswatch_endopoint
```

## [3] Create Rebase Branch

Create a new Rebase branch that will receive the result of the rebase.
```
git checkout -b rebase/feature/kidswatch_endopoint
```
## [4] Perform the rebase 
Conflicts may happen here. Manage them if necessary.

```
 git rebase master
 ```
## [5] Merge the rebase branch to Master branch

Select Master branch (target branch of delivery)
```
git checkout master
```
Merge the changes found on the rebase branch
```
git merge rebase/feature/kidswatch_endopoint
```
## [6] Compile & Test
Make sure the result can be compiled. Eventually, test it.
```
make clean
make
```

## [7] Set version of the release

Set a new release version from cumulis_dl/pom.xml
```
vi cumulis_dl/pom.xml
```
## [8] Update the RELEASE node

Modify RELEASE.txt accordingly.
```
vi RELEASE.txt
```
Save the section corresponding to the release into a temporary file
```
head -20 RELEASE.txt >/tmp/commit
```
## [9] Commit

Commit the changes.
```
git add ...
git rm ...
git commit -a -F /tmp/commit
```

## [10] Tag
Tag the release.
```
git tag -a -F /tmp/commit vX.Y.Z kjl5j62
```

## [11] Push to cloud

```
git push origin master
git push --tags origin master
```

## [12] Repeat to step 2 for next delivered branch
