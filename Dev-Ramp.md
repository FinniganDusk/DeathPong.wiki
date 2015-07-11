# So ...
you want to be a developer. Here is the nitty gritty.

# GitHub
Obviously you have at least come to our little home on github (https://github.com/FinniganDusk/DeathPong). That is a good start. The take away here is that we use this to share our code with the world.

# What is Git
Git is a system for managing code. GitHub uses Git to provide cloud based repositories.

# Using Git
There are many tutorials out there on the web. Bottom line is this ... You can you Git from the command line or you can you an app on your system to help out with the details. For the faint at heart I recomend getting a copy of SourceTree (https://www.sourcetreeapp.com/) you have to register to get an activation key otherwise it just works for a brief period of time. Although my personal preference is Tower (http://www.git-tower.com/) although it is only for the mac and is not free.

# So what do i do now?
I'm not going to go into details but here is what you need to get a copy of DeathPong. 

- Clone the repo. In SourceTree click New Repository and select clone from a URL. Copy and past our git url (https://github.com/FinniganDusk/DeathPong.git). Its probably going to ask you where to put the repo on your system. This will get you read access and you can specify your github id and password to get write access.

- Bingo! Your in. Use your fav editor to open the directory where you stored the repo when you cloned it and your golden.

# The Branch

## Out on a limb
When you first clone the repository you will have checked out the MASTER branch. This is the default branch and usually represents the most stable code that we have going.

Other branches will be created. Meaning a branch is a copy of the code as it existed at some point in time. A branch is created to begin work on a new feature or to fix a bug. The branch you are currently using is call HEAD.

## Go Fetch
You will want to do a FETCH when you start coding. Fetch goes up to the repository and compares what it has with what you have. The results is an up/down count. The up count is how many commits your have not made available. The down count are the number of commits which need to be retrieved. 

## A lesson on the branch 
No that you have the repo you can go ahead and explore, make changes, break things, add things, and delete other things without creating a problem for anyone other than yourself :) By default you will have the MASTER branch checked out. The point is that when you do make changes your SourceTree will show you what has changed. The idea is that one or more of these changes will need to be shared with the rest of us when your ready to do so.

## Fast Forward or Rewound
We are not talking about cassette tapes. Fast Forward means that your local copy of the repo has commits which have not been pushed to the repo. Rewound means that others have pushed changes that you do not have.

# I wanna make some updates

## Go right ahead
Have at you ... change away. What you will notice in SourceTree is that it will identify each file that you add, delete or modify. These can be seen by looking at the working copy.

## You broke it you bought it
Make sure that your changes are appropriate and such because everyone will know if you broke something :)

## You gotta stage
So the working copy shows all of your changes. What we want to do is make some commits by adding the files into the staging area. This is done in SourceTree by checking the box next to the file.

## Commitment Problems
You can have one or many files in a commit. One you have selected them, just click the commit button and make a comment. Usually identify the issue in GitHub by its number and a small comment ... i.e., '#420 fix a very bad bug'. 

## Be pushy for once in your life.
So one your commit is created you just need to PUSH. Push is the operation that takes your commits and pushes them up into the repository.

# Other people made some updates
This will result in your local branch falling behind the repository because others have made changes and you don't have them. This is usually represented in SourceTree by a down arrow following by the number of commits you are missing. 

## Pull my finger
You can perform a PULL operation which will do just that ... It pulls all of the changes that are in the repository down into your local repository.

# Conflict
Conflicts happen when you have modified a file that someone has already modified. So its your job to figure it out. This usually means scanning the file for the differences and picking which changes you want.

#So now you know!