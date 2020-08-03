# 1. References 

This Wiki page is based on [Code Submission](https://kaios-my.sharepoint.com/:p:/g/personal/seinlin_li_kaiostech_com/EbDl4kkiveBGoKpfe7E4uowB287VIRL4T4rtRfweCnP7lg?rtime=ZUDpBUnP1kg)  powerpoint presentation.  

It provides additional information that are not explicitly found into the original document but also want to be a reference document for all of us and new comers.  


# 3. Repositories Overview

The process involves 3 git repo:
* The gitlab or KaiOS repo: the master. This is our gitlab original repo.    
* The developer repo: this is a fork of the master repo above that is dedicated to the developer and become his sandbox.  
* The local copy repo: this is the repo clone locally on each developer computers.  

```
                     Fork
Gitlab ------------------------------------> Developer
Repo   <------------------------------------    Repo   
  |      Send Merge request / Review / Merge    ^
  |                                             |
  |                                             | Clone / Push
  |                                             |
  |             Pull / Fetch                    |
  l-----------------------------------------> Local
                                               Repo       
```

**NOTE**: The direction of data flow is turning counter clock wise. This is to protect the Gitlab Repo from unfortunate changes or operations.     
 

# 3. Forking the Git repo  

The Gitlab (or KaiOS) repo is forked for a dedicated developer.   

This is done from the web interface directly by clicking the 'fork' link and selecting the target name space which should usually be your name (select it).   

From that moment, you have your own dedicated repo. For example, for empowerthings, my developer repo will have the address:   

```
 git@git.kaiostech.com:raffi.semerciyan/empowerthings.git
```

This operation is usually done only once.  


# 4. Clone your local copy

Then the developer clones the developer repo to his local computer.  

```
git clone git@git.kaiostech.com:raffi.semerciyan/empowerthings.git
```

You have to setup an additional remote repo for later:  

```
git remote add gitlab git@git.kaiostech.com:cloud/empowerthings.git
```


so that you now have 2 remote repos: 
```bash
raffi@iot-micro-raffi ~/work/dev/empowerthings.rs > git remote -v
gitlab	git@git.kaiostech.com:cloud/empowerthings.git (fetch)
gitlab	git@git.kaiostech.com:cloud/empowerthings.git (push)
origin	git@git.kaiostech.com:raffi.semerciyan/empowerthings.git (fetch)
origin	git@git.kaiostech.com:raffi.semerciyan/empowerthings.git (push)
raffi@iot-micro-raffi ~/work/dev/empowerthings.rs >
```


# 5. Work   

The developer gets his requirements from his assigned bugzilla bug, for example bug 60134.    
The developer develops and makes whatever changes that are required to his local repo.
For that purpose, he creates his own development branch for that particular bug.  

For example, suppose I want to patch branch: 0.109.15-patches. I have two branches in my repo:  

```bash
raffi@iot-micro-raffi ~/work/dev/empowerthings.rs > git branch -a | grep 109.15
  remotes/gitlab/0.109.15-patches
  remotes/origin/0.109.15-patches
raffi@iot-micro-raffi ~/work/dev/empowerthings.rs >
```

We are going to ignore the origin branch (i.e. the branches coming from the Developer Repo). We will only use the gitlab branches and start from there as they are the reference and contain the latest code. 

```bash
git checkout gitlab/0.109.15-patches
git fetch gitlab
git pull gitlab 0.109.15-patches
git checkout -b raffi/60134-store-event-enhancements-to-add-missing-fields-or-missing-field-values
```

**NOTE**: This is true for any branch including 'master' branch.   

From there you perform your modifications. 

**Advice**: 
Ideally, only one commit is preferred when submitting for merge. But to secure your own work, if you need more than one day to implement, then it is better you perform intermediary commits and you push it to your developer repo at the end of your working day or even whenever you feel like you need a backup somewhere. This insure you have a copy of the work of the day somewhere else than your local repo.   


# 6 Squelsh Commit


Let's suppose I made 3 commits and I made 3 push to my Developer Repo. I will have the following log history (I have 3 lines with Bug 60134):   

```
raffi@iot-micro-raffi ~/work/dev/empowerthings.rs > git log
commit 8f9d9e579a9bc43f12a54356900cd
Author: Raffi <raffi.semerciyan@alcatelonetouch.com>
Date:   Thu May 2 17:45:23 2019 -0700

    Bug 60134 - Bug 60134 - store-event-enhancements-to-add-missing-fields-or-missing-field-values. r=Ronald

raffi@iot-micro-raffi ~/work/dev/empowerthings.rs > git log
commit 3493aa6b7097e7f367c676308e48876cb3c660bc
Author: Raffi <raffi.semerciyan@alcatelonetouch.com>
Date:   Thu May 2 17:42:52 2019 -0700

    Bug 60134 - store-event-enhancements-to-add-missing-fields-or-missing-field-values

commit eaf1a7380154f41d14af72a0b4f4d2bf7651dd62
Author: Raffi <raffi.semerciyan@alcatelonetouch.com>
Date:   Thu May 2 17:39:31 2019 -0700

    Bug 60134 - removed standalone test folder in cumulis_fe3 and created symbolic link from common

commit 1919c217473c9f267e52097095bf81ad4ce66d37
Author: Raffi <raffi.semerciyan@alcatelonetouch.com>
Date:   Thu Apr 25 15:41:47 2019 -0700

    bug 60348 - forgot to undo some changes for the nats subscription manager. Also include fix for 60884.

...
...
...
```

The first problem is that the very first commit for this bug doesn't have the right comment. It should be of the form:   
```
Bug 60134 - store-event-enhancements-to-add-missing-fields-or-missing-field-values. r=Ronald
```

**NOTE**: My latest commit has the right form. Unfortunately, the very first one is the one that is going to be retained so this means we have to rewrite the comment for this very first commit.   

Additionally, the other problem is that we have to **squash** all these 3 commits into a single one.   
   
To do that, you have to identify the commit id prior to the commit you want to squash to. Here, according to above example it is 1919c217473c9f267e52097095bf81ad4ce66d37 (which is one commit after the one I want to squash to).   

Then execute this command:   
```bash
raffi@iot-micro-raffi ~/work/dev/empowerthings.rs > git rebase -i 1919c217473c9f267e52097095bf81ad4ce66d37
```

It will show the 3 commits in the order of creation (first commit is the oldest and latest commit is the latest) with the 'pick' directive as the default action to perform:   
```
pick eaf1a73 Bug 60134 - removed standalone test folder in cumulis_fe3 and created symbolic link from common
pick 3493aa6 Bug 60134 - store-event-enhancements-to-add-missing-fields-or-missing-field-values
pick 8f9d9e5 Bug 60134 - store-event-enhancements-to-add-missing-fields-or-missing-field-values. r=Ronald
...
...
...
```

If you want to change the commit message, you will need to change the action for the very first commit with **'reword'** and all the others with **'fixup'** as shown in the example below:   

```
reword eaf1a73 Bug 60134 - removed standalone test folder in cumulis_fe3 and created symbolic link from common
fixup 3493aa6 Bug 60134 - store-event-enhancements-to-add-missing-fields-or-missing-field-values
fixup 8f9d9e5 Bug 60134 - store-event-enhancements-to-add-missing-fields-or-missing-field-values. r=Ronald
...
...
...
```
A new screen will appear to change the comment (because of the **'reword'** directive). This is the moment where you have to change the comments to the appropriate value. Something like this:  

```
Bug 60134 - Store event enhancements to add missing fields or missing field values. r=Ronald
```


If you want to keep the very first commit message, you just need to keep the action for the very first commit with **'pick'** and all the others with **'fixup'** as shown in the example below:   

```
pick eaf1a73 Bug 60134 - removed standalone test folder in cumulis_fe3 and created symbolic link from common
fixup 3493aa6 Bug 60134 - store-event-enhancements-to-add-missing-fields-or-missing-field-values
fixup 8f9d9e5 Bug 60134 - store-event-enhancements-to-add-missing-fields-or-missing-field-values. r=Ronald
...
...
...
```

# 7. Rebase 

Since the moment when I started to work on 0.109.15-patches (and forked a new branch from it) and the moment when I want to submit the patch, there might have been some modifications on that same branch. I have to rebase my work before submitting.   

```bash
raffi@iot-micro-raffi ~/work/dev/empowerthings.rs > git fetch gitlab
remote: Counting objects: 14, done.
remote: Compressing objects: 100% (14/14), done.
remote: Total 14 (delta 1), reused 3 (delta 0)
Unpacking objects: 100% (14/14), done.
From git.kaiostech.com:cloud/empowerthings
   1919c21..f98547f  0.109.15-patches -> gitlab/0.109.15-patches
   e9a0284..b698884  jio-0.96.9-release -> gitlab/jio-0.96.9-release
   c0514c8..229bf74  master     -> gitlab/master
raffi@iot-micro-raffi ~/work/dev/empowerthings.rs >
```

Indeed, some modifications occurred on the exact same branch. I need to apply them in my own local repo by performing a rebase:  

```bash
raffi@iot-micro-raffi ~/work/dev/empowerthings.rs > git rebase gitlab/0.109.15-patches
First, rewinding head to replay your work on top of it...
Applying: Bug 60134 - store-event-enhancements-to-add-missing-fields-or-missing-field-values. r=Ronald
Using index info to reconstruct a base tree...
M	.version
M	RELEASE.txt
M	cumulis_dl3/pom.xml
<stdin>:168: trailing whitespa
...
...
...
```

and fix eventual conflicts until they are all fixed:  

```bash
raffi@iot-micro-raffi ~/work/dev/empowerthings.rs > git rebase --continue
Applying: Bug 60134 - store-event-enhancements-to-add-missing-fields-or-missing-field-values. r=Ronald
Applying: Corrected a compilation issue.
raffi@iot-micro-raffi ~/work/dev/empowerthings.rs > 
```

# 8 Push to Developer Repo

Finally, you are ready to push the changes to the developer repo on its own branch:  

```bash
raffi@iot-micro-raffi ~/work/dev/empowerthings.rs > git push -f origin raffi/60134-store-event-enhancements-to-add-missing-fields-or-missing-field-values
Counting objects: 45, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (19/19), done.
Writing objects: 100% (26/26), 6.74 KiB | 0 bytes/s, done.
Total 26 (delta 12), reused 4 (delta 1)
remote: 
remote: To create a merge request for raffi/60134-store-event-enhancements-to-add-missing-fields-or-missing-field-values, visit:
remote:   https://git.kaiostech.com/raffi.semerciyan/empowerthings/merge_requests/new?merge_request%5Bsource_branch%5D=raffi%2F60134-store-event-enhancements-to-add-missing-fields-or-missing-field-values
remote: 
To git@git.kaiostech.com:raffi.semerciyan/empowerthings.git
 + eaf1a73...a842a44 raffi/60134-store-event-enhancements-to-add-missing-fields-or-missing-field-values -> raffi/60134-store-event-enhancements-to-add-missing-fields-or-missing-field-values (forced update)
raffi@iot-micro-raffi ~/work/dev/empowerthings.rs >
```

**NOTE**: Because I locally cloned the repo from my Developer Repo, the origin is my Developer Repo.   


Possible Error:   
If you get:  
```
 ! [rejected]        raffi/60134-store-event-enhancements-to-add-missing-fields-or-missing-field-values -> raffi/60134-store-event-enhancements-to-add-missing-fields-or-missing-field-values (non-fast-forward)
```

Then you forgot the **-f** option to git push command.   


# 9. Create a Merge Request

You have 2 ways:  

## 9.1 From the URL generated by git   

Once you push your development branch to your Developer Repo, git is going to print something like:    

```bash
raffi@iot-micro-raffi ~/work/dev/empowerthings > git push origin raffi/62129-account-with-data-root-permission-cannot-assign-role-to-account
Counting objects: 25, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (10/10), done.
Writing objects: 100% (13/13), 1.19 KiB | 0 bytes/s, done.
Total 13 (delta 7), reused 0 (delta 0)
remote: 
remote: To create a merge request for raffi/62129-account-with-data-root-permission-cannot-assign-role-to-account, visit:
remote:   https://git.kaiostech.com/raffi.semerciyan/empowerthings/merge_requests/new?merge_request%5Bsource_branch%5D=raffi%2F62129-account-with-data-root-permission-cannot-assign-role-to-account
remote: 
To git@git.kaiostech.com:raffi.semerciyan/empowerthings.git
 * [new branch]      raffi/62129-account-with-data-root-permission-cannot-assign-role-to-account -> raffi/62129-account-with-data-root-permission-cannot-assign-role-to-account
raffi@iot-micro-raffi ~/work/dev/empowerthings >
```

So you can directly copy/paste the URL 'https://git.kaiostech.com/raffi.semerciyan/empowerthings/merge_requests/new?merge_request%5Bsource_branch%5D=raffi%2F62129-account-with-data-root-permission-cannot-assign-role-to-account' into your web browser to directly fill the remaining items of the merge requests.  


In particular, you have to pay attention to:  

* the assignee: it should be the reviewer that you put into the commit comment.   
* the target branch: it should go to the right target branch  
* the repo: it should go to the gitlab repo   


## 9.2 Create from Gitlab  

Open Gitlab, go to your Developer Repo web interface, go in the commits section, and select the branch that you pushed from your local repo and that will be the principal of your merge request. At the top right of the commit list, you should see a 'Create Merge Request' button. Click on it.   

By default it will take the latest committed branch. If it is not the one you would like to merge, change it accordingly.  

Do not forget to merge a branch from your Developer Repo to a branch (either master or a patch branch) of the Gitlab repo.   

Specify the assignee, and create the MR.  


# 10 Ask the reviewer for Review 

You can ask the reviewer to review your MR by providing the Bugzilla URL of your bug.

The reviewer will:

* check the bug in Bugzilla
  In bugzilla, there is a link in the "Attachments" section that will directly link to the Gitlab MR page. 

* in Gitlab, the reviewer will be able to check the code. 

From gitlab, the reviewer will be able to go back to the Bugzilla bug by clicking the bug id. 

If ok, the reviewer will click the 'details' link to the right of the MR and put a + as the review value with some comments. 



# 11. Merge

Once reviewer approve with a +, then it is possible to merge the patch to the gitlab repo. 


# 12. Create a new MR for a Bug that has already received some commits/MRs. 

There are cases when you want to create a new MR for a bug that already received an MR for that same target bug. 

This can be: 
* A bug that has been reopened. 
* A bug that hasn't been corrected but just temporarily worked around and you may have found a better temporarily fix or even a definitive fix.

Whatever the case, you can use the exact same bug ID to create the MR. However, you have to change the wordings of your COMMIT message as follow: 

Bug XXXXX - Follow-up: Finally the root cause has been found. Correcting the issue. r=John.Smith
or
Bug XXXX - Part 2: Some exception cases have been missed. Adding these cases in the work around. r=John.Smith

     
