    $ ssh developer@coursepark.local    (bluedrop)
    $ git config --global user.name "Your Name Comes Here"
    $ git config --global user.email you@yourdomain.example.com

##Feature workflow (always create a new branch to work on)
    :>git checkout –b erin_sandbox			(added -b to create a new branch)
    :>git add .                                         (use git add -u to add the deleted files)
    :>git status					(check status)
    :>git ci –m “… Closes #x”			  	(GitHut will close Issue x; to reference, use ref #x)
    :>git status					(check status again)
    :>git log

    (if the branch has been pushed to github, ingore rebase on the branch, just make sure all branches are updated before merge)(the next paragraph)
    :>git fetch 					(on sandbox branch)
    :>git rebase origin/master
    :>git rebase –i origin/master  			(modify to pick or squash, first to Pick, others to Squash)
                                                        (next screen to choose ci message)

    :>git checkout master
    :>git fetch
    :>git rebase origin/master
    :>git merge erin_sandbox
    :>git log
    :>git push

Notes:  
    1. git update does fetch and rebase  
    2. git merge mater (if my own branch is on github, since git update only updates master/qa/stable)  

##Update qa branch (Staging server)
    :>git checkout qa
    :>git fetch
    :>git rebase origin/qa
    :>git merge origin/master
    :>git push

##Conflict on commit:
    :>git status			  	(to know which file has the conflict)
    (modify the file; added another person’s modify to mine)
    :>git add {fielname}
    :>git status
    :>git rebase –continue  		  	(continue the previous rebase process)
    :>git push

##Conflict on merge:
    found out which file has conflicts on the merging return messages
    edit the file
    :>git add {fielname}
    :>git status
    :>git ci -m ""
    Once commit, the merging transaction will be completed.

##Hot fixes on Master and Stable:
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

##Hot fixes on Stable only:
    :>git checkout stable
    (edit the file)
    :>git add.
    :>git ci –m “Addd VERSION file to stable. Closes #x”
    :>git fetch
    :>git rebase origin/master 	  	  	(Oops, wrong branch)
    :>git rebase –- abort  	  		(abort the previous rebase process)
    :>git rebase origin/stable
    :>git push

##Updating the Virtual Machine
    :> cd ~/updates
    :> ./update.sh

##Update master from github
    :>git pull			(in master branch) 

##Branch create branch/merge branch
    :>git branch                        (review all branches)
    :>git checkout -b erin_sandbox	(create branch)
    :>git erin_sandbox			(switch branch)
    :>git merge master			(in erin_sandbox branch) 
    :>git branch -D erin_sandbox	(delete branch)

##Add/commit the change
    :> git status
    :> git diff
    :> git add {filename} OR :> git add .	 (add everything)
    :> git commit –m “{put comment here}”
    :> git log (show where the commit is)
    :> git push (push to GitHub)

##Fixing un-committed mistakes
    :> git reset --hard HEAD

##Revert staging file 
    :>git reset {filename}

##Restore uncommitted file (not yet staging)
    :> git checkout – {filename}    	  	(restores hello.rb to the version in the index)
    :> git checkout  HEAD {filename}           	(restore hello.rb to the version in the HEAD revision)

##Undo the last commit
    :> git reset --soft HEAD^   
    :> edit
    :> git commit -a -c ORIG_HEAD

##Update my working directory (update all branches)
    :> cd ~/sites/coursepark/scripts/git
    :>git stash
    :>git update
    :>git stash apply
    :>git stash drop

##Hard update after each iteration
    :>git checkout stable
    :>git fetch
    :>git reset --hard origin/stable

##Local branch to github
    :>git push origin erin_473 (first time to create the branch in repository)
    :>git add . 
    :>git ci -m ""
    :>git merge master       (similar to git update)(once push to github, git update won't work)
    :>git push   
    :> (when merging the branch back to master, don't use rebase) 

##migrate code to staging (code only)
    make sure the code in my local is up-to-date 
    :>git checkout master
    :>git merge-qa 
    :>git push
    wait a minute and it should automatically get pushed to staging

##submodule##
    :>git submodule update

##to revert the push##
    **(not to use this unless it's very necessary; and only use it when nobody makes any commit in-between)**
    (after done this, send out an email to ask everyone to reset their master branch)
    :>git push -f origin HEAD~1:master      (~1 means to revert one push)
    :>git reset --hard origin/master