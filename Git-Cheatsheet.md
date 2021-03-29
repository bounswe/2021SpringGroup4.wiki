This page carries the intention to help out team members on how to use git with basic commands & tricks. It's subject to updates via editing.




	init 		  :	after you cd to the folder on which you want to use git, simply "git init"
				for git to create a /.git folder to initialize an empty Git repository.
				This isn't talking to anybody else, no connection required, just a folder system
				for git to work. You can put anything in it.


	clone    	  :	used to target an existing repository and create a clone, or copy of the target 
				repository.. 

				Target repo can be local or remote.

				Can be used by a programmer/contributor to clone a project existing in a server,
				or can be used to clone the project to other servers for storage systems with
				multiple servers.

				it'll clone all the git subsystem of that repo including branches, every single
				commit, where the head was, etc.

				ex: "git clone URL <local_repo>" clones repo in URL into given local repo

	status  	:	Shows you how different you are from the current version of the project on git 
				servers.. 

				Lets you know if you need an update/a new pull.

				Will only tell you the differences on your current branch. Should you want a 
				comparison of the branches, go with "git diff"

				ex: "git status"

	add		:	Use this command to give the right to contain the given files to the repository.
				After you "add" a file to a repo, then it will be a part of your repo on your
				local machine. When you update or push your project, the added files will also be
				pushed onto the server.

				add writes files to your repo, by "copying" them in your local repo.

				The copy created by add, will also have labels on them, and an ID. Add literally
				takes your files into a structure which makes git work the way it does.

				This copy created and labeled by add is not ready to be pushed yet.

				ex: "git add my_new_file.txt"

	commit		:	Creates a "commit object" out of your local repo, and includes the ID and the tags
				given by add. 

				A commit's ID can be referred to with some starting digits of its complete ID if it distinguishes it from others.

				This commit object is ready to be pushed onto the server.

				ex: "git commit" or "git commit -m 'commit message'"


	- When you commit your repo and add more files afterwards, your last commit still counts and 
	exists being ready to push. Add just adds more files on top of it, doing what it always does.
	  This means commit and add work in a cycle until the contributor pushes the changes.

	- Every "add" is unique with its ID, hence, every "commit" is unique in a repository.

	- Once you commit, the commit object is immutable and never changes.


	branch 		:	A branch represents an independent line of development. Branching means you diverge 
				from the main line of development and continue to do work without messing with that 
				main line. You can think of them as a way to request a brand new working directory, 
				staging area, and project history.

				The git branch command lets you create, list, rename, and delete branches. 

				ex: "git branch" 				will list you all branches in your repo.
				    "git branch <branch>" 		        will create a new branch called <branch>.
										won't check out the newly created branch.
				    "git branch -d <branch>"                    will safely delete specific branch, meaning it 
                                                                                will prevent deletion in case there are unmerged 
                                                                                changes.
				    "git branch -m <new_name>"			will rename your branch.

	checkout	:	Allows you to switch between branches, so your next change/push will affect 
				the branch/line of development of your choosing.

				works hand-in-hand with git branch. When you want to start a new feature, you 
				create a new branch off master using "git branch new_branch". Once created you can 
				then use git checkout to switch to that branch.

				ex: "git checkout new_branch"

				From this point on, your repo will advance "new_branch" with your new commits.

				Say you're working with 2 branches: master and feature. Once you check out feature,
				then you commit some changes, the newly created commit object will only advance
				the feature branch/tag. Those changes won't be committed, hence won't be pushed on
				the master branch.


	- There's a branch named <HEAD> that acts like a pointer and always points out the last commit in
	the current checkout branch. It can be understood as the "current branch".	
	  Hence, when we commit, not only the checked-out branches advance, but the HEAD will also start
	to point out the last commit for feature, namely the current branch.
	  When you checkout to a new branch, or to an existing branch, HEAD will point the new one.

	- What is "staging"? When you "add" a file to your local repo, the git now knows what changes
	occurred.. That's basically what staging is.
	  These changes take affect when you actually "commit" the changes to an object file. 

	- A typical git workflow would look like this:

	branch 		-->		check out 		-->		edit	  -->	  test     -->    add 
	feature				feature                                     													 
                                                                                               |              |
												   |              |					                    

  	merge         <--		check out		<--		test	  <--	  merge	   <--	 commit   
    feature			        master		    		                         master


	log		:	Displays a history of commits, which can be detailed with additional
				flags like "--all", "--decorate", "--pretty"...

	merge		:	Most common use is to merge two different branches into one common history.
				Git will find the LCA (lowest common ancestor) of two branches, and considering all the committed
				changes for these branches, and unify them as one node in the development
				tree..

				should git encounter a piece of data that is changed in both histories it 
				will be unable to automatically combine them. This scenario is a version control 
				conflict and git will need user intervention to continue. 

				merge will also merge the different commit objects of branches into one, and will
				move the head pointer to the newly merged development node.

				ex:     # Start a new feature
					git checkout new-feature master		        //create new branch
					# Edit some files
					git add <file>
					git commit -m "Start a feature"
					# Edit some files
					git add <file>
					git commit -m "Finish a feature"
					# Merge in the new-feature branch
					git checkout master				//switch to master first
					git merge new-feature				//merge
					git branch -d new-feature			//delete the feature

	reset 		:	say you want to move to one of the previous commits on your current branch.
				just "git log --graph --decorate --all" to see your previous list of commits
				and their IDs (hashed strings), and then, "git reset --hard <beginning of ID>"
				to return back to that commit.

				Git never throws things away. So when you turn back to a prev. commit, 
				its kids will be orphans in the development tree. You can always turn back
				to these orphans when you want.

				ex: "git reset --hard 8b899"

				You can also reset back to a previous commit for master, even after a merge
				with another branch.


	- Say you have 2 branches: feature and master. Before you merge these into one, you wanna make
	sure the feature works with master's most updated version.
	  To do this, simply checkout to feature, "git merge master" (you're not merging feature into
	master, but you're merging master into feature), and test. If it works, checkout to master, and 
	"git merge feature".
	  This is convenient as merging feature into master and master into feature are the same thing,
	you did it before and tested if it worked. Then you switched to master and merge feature in it.
	Now git doesn't have to create a new commit object, it already did it!
	  No more tests are necessary. Your lowest node in development tree has to work.

	- So far we haven't dealt with remote computers, but only worked on our local. Only way git allows
	you to interact with remote systems are the commands "push", "pull", "fetch" (and "clone").


	push 		:	used to upload local repository content to a remote repository.

				Just like you having the last commit in your local, there is a last push in 
				the remote server, which is called "Origin/Master". Once you push changes,
				the remote repo updates its content with what you have.

				see this is exactly the same as running git merge master from inside the remote 
				repository(origin).

				So "origin" means your repo's lastly updated version as a working tree in the
				remote server.

				when you go "origin/branch_name", you mean the branch named branch_name in the
				remote clone of your repository.

				ex: "git push origin master" to push your master into origin.

	pull 		:	The git pull command is actually a combination of two other commands, "git fetch" 
				followed by "git merge". In the first stage of operation git pull will execute a 
				git fetch scoped to the local branch that HEAD is pointed at. Once the content 
				is downloaded, git pull will enter a merge workflow. A new merge commit will 
				be-created and HEAD updated to point at the new commit.

				When you're locally developing your project, but some pushes occurred since you
				last pulled, git pull will download the new content and "merge" with your
				local changes.