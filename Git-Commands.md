    $ ssh developer@coursepark.local    (bluedrop)
    $ git clone git@bitbucket.org:coursepark/bln-web.git
    $ cd to the directory
    $ git config --global user.name "Erin Wu"
    $ git config --global user.email "erin@coursepark.com"
    $ git config --global color.ui true

## Add/commit the change
    :> git status
    :> git diff
    :> git add {filename} OR :> git add .	 (add everything)
    :> git commit –m “{put comment here}”
    :> git log (show where the commit is)
    :> git push (push to GitHub)

## Branch
    :>git checkout –b erin_sandbox			(added -b to create a new branch)
    :>git add .                                         (use git add -u to add the deleted files)
    :>git status					(check status)
    :>git ci –m “… Closes #x”			  	(GitHut will close Issue x; to reference, use ref #x)
    :>git status					(check status again)
    :>git log

    (get latest code)
    (if the branch is only local and has NOT been pushed to github
    :>git update					(any branch) 
    **OR**
    (if my own branch is on github) 
    :>git update	                                (on erin_sandbox branch)
     
    (Merge back to Master)  
    (if the branch is only local and has NOT been pushed to github)
    :>git rebase –i origin/master  (on erin_sandbox branch, first to Pick, others to Squash; next screen to choose ci message)
    **OR**
    (if my own branch is on github) 
    :>git pull origin erin_sandbox	                (on erin_sandbox branch)(to make sure haveing other's people modification) 

    :>git checkout master
    :>git update
    :>git merge erin_sandbox    
    :>git log
    :>git push
    :>git branch -d erin_sandbox	                 (delete branch)

Notes:
 
    1. git update = git pull & git rebase origin/master & git rebase origin/qa & git rebase origin/stable

## Conflict on branch commit when rebasing:
    :>git status			  	(to know which file has the conflict)
    (modify the file; added another person’s modify to mine)
    :>git add {fielname}
    :>git status
    :>git rebase –continue  		  	(continue the previous rebase process)
    :>git push

## Conflict on branch commit when merging (have pushed to Github):
    found out which file has conflicts on the merging return messages
    edit the file
    :>git add {fielname}
    :>git status
    :>git ci -m ""
    Once commit, the merging transaction will be completed.

## Conflict using local or remote:
    git checkout --ours .
    git checkout --theirs .

## Squash before merging:
    :>git rebase -i origin/master
    :> (Line 2 changes ; changed the `s` to an `f`)
```
pick 0d6274fe Refactor structure of services
f c1fd1b09 Fix discussion ordeR

# Rebase 1877a8f8..c1fd1b09 onto 1877a8f8 (2 commands)
#
# Commands:
# p, pick = use commit
# r, reword = use commit, but edit the commit message
# e, edit = use commit, but stop for amending
# s, squash = use commit, but meld into previous commit
# f, fixup = like "squash", but discard this commit's log message
# x, exec = run command (the rest of the line) using shell
# d, drop = remove commit
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
#
# Note that empty commits are commented out
```

## migrate all code to staging (code only)
    make sure the code in my local is up-to-date 
    :>git checkout master
    :>git merge-qa 
    :>git push
    wait a minute and it should automatically get pushed to staging
    OR 
    :>git checkout qa
    :>git fetch
    :>git rebase origin/qa
    :>git merge origin/master
    :>git push

## Hot fixes on QA and Stable:
    (on master branch)
    :>git co qa (or stable)
    :>git cherry-pick {hashnum}  e.g. e320fb8aa2e8d1e86f7c479e86dc451e42fa0741
    :>push
     OR
    (after file modified and committed on master)
    :>git log 	
    (copy hashnum for the commit)
    :>git checkout stable
    :>git fetch					(update stable branch )
    :>git rebase original/stable		(update stable branch )
    :>git cherry-pick {hashnum}			(only want to move a certain commit to Stable)
    :>git log					(should see the commit to be brought over to Stable)
    :>git push					(push to both Master and Stable)

## Hot fixes on Stable only:
    :>git checkout stable
    (edit the file)
    :>git add.
    :>git ci –m “Addd VERSION file to stable. Closes #x”
    :>git fetch
    :>git rebase origin/master 	  	  	(Oops, wrong branch)
    :>git rebase –- abort  	  		(abort the previous rebase process)
    :>git rebase origin/stable
    :>git push

## Updating the Virtual Machine
    :> cd ~/updates
    :> ./update.sh

## Restore unstaging filess (not yet git add .)
    :> git checkout – {filename}    	  	(restores hello.rb to the version in the index)
    :> git checkout HEAD {filename}           	(restore hello.rb to the version in the HEAD revision)
    :> git checkout master app/mockups/course_uploader.html

## Revert staging files (after git add .)
    :>git reset {filename}
    :> git reset --hard HEAD

## Undo the last commit
    :> git reset --soft HEAD^   
    :> edit
    :> git commit -a -c ORIG_HEAD (and then # out the commit message)

## pull wrong branch to master  ( on master, I did git pull origin CP-111)
    :> git reset --hard origin/master

## Update my working directory (update all branches)
    :> cd ~/sites/coursepark/scripts/git
    :>git stash
    :>git update
    :>git stash apply
    :>git stash drop

## Hard update after each iteration
    :>git checkout stable
    :>git fetch
    :>git reset --hard origin/stable

## Update submodule##  (submodules don't bring in the latest version when switching branches)
    run the following commands under ~/sites/coursepark   
    :>git submodule sync 
    :>git submodule update

## Wrong submodule in the branch## 
    go into master and see what commit it is currently referencing
    switch back to your branch
    cd vendor/puppet and checkout that exact commit
    cd back to the root coursepark directory
    add vendor/puppet
    git commit

## to revert the push##
    **(not to use this unless it's very necessary; and only use it when nobody makes any commit in-between)**
    (after done this, send out an email to ask everyone to reset their master branch)
    :>git push -f origin HEAD~1:cp-2182_paid_course_2_buttons    (~1 means to revert one push)
    :>git reset --hard origin/cp-2182_paid_course_2_buttons

## Pull Request on GitHub##
    :)git push origin {branch_name}
    on Github, switch the branch
    "Pull Request"
    Click on Master to switch the Pull-against branch (e.g. from master to translate)
    "Update Commit Range"
    Fill out the form and submit

## Pull a new remote branch to local
    :) git fetch
    :) git pull
    :) git co cp-230_remove_subscriptions_from_market_and_search

## Submodule code update
    :) git checkout -b cp-123_update_puppet
    cd to the submodule directory
    :)git checkout master
    :)git pull
    update the code
    :)git add .
    :)git ci -m "new code update"
    :)git push origin master   (should show at https://github.com/CoursePark/puppet/commits/master)
    cd back to the sites/coursepark; do a commit, a push, and have a pull request on github

## Abort a in-progress merge
    :)git merge --abort

## Un-do a pull to local branch temporarily; don't do any commit later on until another pull.
    :)git reset HEAD@(1)

## Git Hook: To force a commit when the pre-commit hook returns false
    :) git commit --no-verify   
    https://github.com/CoursePark/coursepark/pull/1911#issuecomment-16870851

## release to Staging
    :) make sure YOUR-BRANCH-NAME has the latest code with latest master merged in
    :) git checkout staging
    :) git pull origin staging
    :) git merge master
    (if something wrong: git reset --hard origin/master, but then need to make sure all branches that were pushed to staging that is not on Master should be merged in again)
    :) git merge YOUR-BRANCH-NAME
    :) git push --force origin staging
    https://bitbucket.org/coursepark/coursepark/wiki/Release_Process
    :) eval `ssh-agent`
    :) ssh-add
    (to open all ports on Dome9)
    :) fab migrate:dbenv=staging
    :) fab build publish:label=unstable sethosts:staging/app deploy

## checkout a file from a particular commit
    :) git checkout 559f3d39c7865540755886fd9b0e98bdad83a9ba -- test/routes/participations/workspaces-participations.route.post.spec.js

## to see what branch what I was before
    :) git reflog master --date=iso

## Node

    - nvm install 6.9.0
    - nvm use 6.9.0
# Npm

    - `npm install --save ...` // updates libraries to the latest

## passphrase

    - ssh-add -K ~/.ssh/ida_rsa

## always ignore a file

    git config --global core.excludesfile ~/.gitignore_global
    echo ".DS_Store" >> ~/.gitignore_global

## after re-base

    git fetch origin
    git reset --hard origin/<branch-name>