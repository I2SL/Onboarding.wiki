# Introduction
In this lesson you'll be introduced to Git - an invaluable version control software that will support the development of your project codebase. We'll be exploring several key functionalities of Git and how to make use of them with some basic commands. Whether you are collaborating on a project or working independently, this will be an important skill to incorporate into your workflow.

# What is Version-Control?
Version control is a piece of software that tracks changes to a Git repository - a special kind of folder that contains your codebase. In doing so, there are three fundamental functionalities that Git enables:

1) It allows you to revert to previous versions of your repository.
2) It allows multiple people to submit changes to the same codebase simultaneously. 
3) It allows you to branch your codebase into multiple renditions to introduce new features or compare competing implementations.

Here we'll go through how to make use of these functionalities.

# The Git Terminal
With git installed, open a Bash terminal by typing 'Git Bash' into your application search bar. You should see something like this:

![bash_window](https://user-images.githubusercontent.com/27661861/200966645-37b4dd7e-34d1-4773-b8b2-4e8bd33343c6.JPG)

The Bash terminal uses [Unix commands](https://www.unixtutorial.org/basic-unix-commands). With them you can move through the directories in your computer, make new files, call some primitive functions, execute other applications, and do a host of other things. Below are a few basic commands that you will likely find yourself using often.

```
ls                 # shows all files/subdirectories in the working directory
cd my_directory/   # enters the directory 'my_directory'
cd ..              # goes to the parent directory
mkdir new_dir      # makes a new directory called 'new_dir' in the working directory
rm my_file.xxx     # removes the file 'my_file.xxx' from the working directory
rm my_*            # removes all files whose names match the prefix 'my_' from the working directory
rm -r my_directory # recursively removes all files in the directory and the directory itself
echo "hello world" # prints 'hello world'
```

Feel free to play around with these!

# Cloning a Repository
In this lesson we'll be cloning this repository so you can get familiar with git and its functionalities before starting to build out your project. First, navigate to the directory on your computer where you wish to download the repository by executing the following in your bash terminal:

```
cd my/desired/directory
```

(*NOTE*: You'll be able to delete it later so don't worry too much about where you put it). 

In your open bash terminal, run the following command:

```
git clone https://github.com/I2SL/Onboarding.git
```
Great! Now you have a local copy of the onboarding repository downloaded to your local machine! 😄 
Time to mess around with it.

If you wish to clone other repositories in the future, the process is nearly identical. You'll just need to [get the repository's url first](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository).

# Pushing Changes

The repository you just cloned now exists in two places:

1) on your machine (local repo)
2) on github's servers (remote repo)

The whole point of doing this is so that you can work on your local repo and 'push' (submit) changes to the shared remote repo. In the remainder of this lesson we'll be making a file containing your bio and pushing it to the version of the repository hosted on github. 

### Make a new file
In your bash command line, enter the 'Onboarding' directory and navigate to the folder titled 'member_bios' by executing:

```
cd Onboarding/member_bios
```

Once here, we'll make a new markdown file called '< firstname >-< lastname >.md' (e.g. 'john-doe.md') with your name in it by running the command:

```
nano <firstname>-<lastname>.md
```

You should see a text editor open up. Type in your first and last name in the editor. Then press `ctrl + X` to close the file. The editor will ask you if you want to save your file so press `Y` to confirm. As an aside, you don't have to edit this file in the terminal if you don't want to. You could use another more enjoyable editor like atom. We're showing you how to do things from the terminal alone so that you have some experience before encountering Lesson 3 where we interact with lab's computing cluster.

Ok, let's see if git has registered this new file in the repository. We'll first navigate back to the root directory of the repo 'Onboarding/' with:

```
cd ..
```

and check its status with:

```
git status
```

You should see some red text with your filename in it under the heading 'Untracked files:'.

![untracked_file](https://user-images.githubusercontent.com/27661861/201016426-6b135d43-b9bc-4226-93ab-8336d02f553d.JPG)

This means that git has seen the new file but it is not tracking it. That is, git has not been told yet that this a file we want to apply version-control to. So lets add it to the list of things git needs to track by entering your filename in the command.

```
git add member_bios/<firstname>-<lastname>.md
```

So far, we've just told git to track changes to this file locally. To get this change on the remote repo we must also 'stage' the file for a 'commit'.

### Commit
A commit can be thought of as a checkpoint in the version history of the repo, kind of like a video game. If you die in a video game level then you respawn at the checkpoint. A commit is similar in that it serves as a save point for the repo that you can jump back to. As you develop your project codebase, it is important to place commits along the way. This way you can choose to revert to past versions of the repo - a particularly useful functionality when you discover that the change you made breaks the project. 

Let's 'commit' the bio file you just made to the onboarding repo by entering:

```
git commit -am "<Your commit message here>"
``` 

Commit messages should provide a brief description of the change you've made, for instance 

```
git commit -am "added <firstname> <lastname>'s bio"
```
### Push
Finally, we'll push this commit to the remoter repo with

```
git push
```

Awesome!🥳 You've just committed your bio file! Now lets actually fill it with more than just your name.
Open up your bio in nano again with

```
nano Onboarding/<firstname>-<lastname>.md
```

In the text editor, write a bio for yourself in the third person.(*NOTE*: This is the bio we'll be using for your lab profile on the I2SL webpage so make sure you're satisfied with it). Again, close the file with `ctrl + X` and save the changes with `Y`. Check to see what the status of the repository is now.

```
git status
```

This time you'll see that git has detected a change in a tracked file, but the file is not yet staged for a commit. So drop a commit of these new changes with 
```
git commit -am "updated <firstname> <lastname>'s bio"
```

and push the changes to the remote repo with

```
git push
```
Nice work! Your completed bio is now be on the remote repo!

# Pulling Changes

In general changes can be made to the remote repo that are not reflected in your local repo (e.g. if a collaborator made updates to the codebase). To get your local repo up to date with the remote, you'll want `pull` those changes before making any edits to your local repo.

Lets try this out. Open the [I2SL Onboarding repository](https://github.com/I2SL/Onboarding) in a new browser tab and click the 'edit' pencil button for the repository README.md. In the section titled 'Members who Completed Lesson 1' insert your name with a ✅ next to it. Then scroll down and click 'commit changes'. This is basically doing `git commit` and `git push` but on the server's end.

To bring your local repo up to speed with the changes in the remote repo, execute the command

```
git pull
``` 

Great! Now your local repo and the remote repo have no discrepancies. 

# Git Workflow Summary

In general, the git workflow for any project can be summarized in the following steps:

0. pull any changes made to the remote by other collaborators `git pull`
1. create new files in your local repo
2. add the new files `git add  <newfilename>`
3. modify the files
4. commit the changes you made to the files `git commit -m "<message>"`
5. push these changes to the remote repo `git push`
6. go to step 3


Congrats! You've just completed Lesson 1! We'll see you in Lesson 2. ✌️  


# OPTIONAL

The following sections introduce more advanced git functionalities that you can incorporate into your workflow.

## Branching and Merging
[Git branching and merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)

The next functionality of git that we will explore is branching

## Checking Out Heads

## Handling Merge Conflicts