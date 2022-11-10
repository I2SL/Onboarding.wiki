# Introduction
In this lesson you'll be introduced to Git - an invaluable version control software that will support the development of your project codebase. We'll be exploring several key functionalities of Git and how to make use of them with some basic commands. Whether you are collaborating on a project or working independently, this will be an important skill to incorporate into your workflow.

# What is Version-Control?
Version control is a piece of software that tracks changes to a Git repository - a special kind of folder that contains your codebase. In doing so, there are three fundamental functionalities that Git enables:

1) It allows you to revert to previous versions of your repository.
2) It allows multiple people to submit changes to the same codebase simultaneously. 
3) It allows you to branch your codebase into multiple renditions which you can work on simultaneously.

When and how to use these functionalities will be the focus of this lesson.

# The Git Terminal
With git installed, open a Bash terminal by typing 'Git Bash' into your application search bar. You should see something like this,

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
In this lesson we'll be cloning [the I2SL onboarding repository](https://github.com/I2SL/Onboarding) so you can get familiar with git and its functionalities before starting to contribute to your project. First navigate to the directory on your computer where you wish to download the repository (note: you'll be able to delete it later so don't worry too much about where you put it). 

In a separate tab, navigate to the Onboarding repository and click the green `<> Code` button on the top-right. Then copy the https:// link that appears in the drop-down menu.

![clone_repo](https://user-images.githubusercontent.com/27661861/200968653-f997f011-35f0-47e2-a61f-f11732d358a2.JPG)

Going back to your open bash terminal, run the following command by pasting the link in the command line
```
git clone https://github.com/I2SL/Onboarding.git
```

Great! Now you have a local copy of the onboarding repository downloaded to your local machine! 😄 
Time to mess around with it.

# Pushing Changes
The repository you just cloned now exists in two places:

1) on your machine (local repo)
2) on github's servers (remote repo)

The whole point of doing this is so that you can work on your local repo and 'push' (submit) changes to the shared remote repo. 
So lets do that. In your bash command line, enter the 'Onboarding' directory and navigate to the folder titled 'member_bios' by executing

```
cd Onboarding/member_bios
```

Once here, we'll make a new markdown file called '<firstname>-<lastname>.md' (e.g. 'john-doe.md') with your name in it by running the command,
```
nano <firstname>-<lastname>.md
```
You should see a text editor open up. Start by typing in your first and last name in the editor. Then press `ctrl + X` to close the file. The editor will ask you if you want to save your file so press `Y` to confirm.

Now lets see if git has registered this new file in the repository. We'll first navigate back to the root directory of the repo 'Onboarding/' with
```
cd ..
```
and check its status with
```
git status
```

You should see some red text with your filename in it under the heading 'Untracked files:'. 

<INSERT IMAGE HERE>

This means that git has seen the new file but it is not tracking it. That is, git has not been told yet that this a file we want to apply version-control to and include in the remote repo. So lets add it to the list of things git needs to track by entering your filename in the command.

```
git add member_bios/<firstname>-<lastname>.md
```

So far, we've just told git to track this file. To get this change on the remote repo we must also 'stage' the file for a 'commit'. A commit can be thought of as a checkpoint in the version history of the repo, kind of like a video game. If you die in a video game level then you respawn at the checkpoint. A commit is similar in that it serves as a save point for the repo that you can jump back to. As you develop your project codebase, it is important to place commits along the way. This way you can choose to revert to past versions of the repo - a particularly useful functionality when you discover that the change you made breaks the project. 

To 'commit' the changes you've just made to the onboarding repo by creating your bio, enter

```
git commit -m "<Your commit message here>"
``` 

Commit messages should provide a brief description of the change you've made, for instance 

```
git commit -am "added <firstname> <lastname>'s bio"
```

Finally, we'll push this commit to the remoter repo with

```
git push
```

Awesome!🥳 You've just committed your bio file! Now lets actually add some of your details to it.
Open up your bio in the nano text editor again with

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
Nice work! Your completed bio should now be on the remote repo.

# Pulling Changes
If any changes were made to the remote repo that are not in your local repo (e.g. if a collaborator made updates to the codebase), then you'll want to get those before making any edits to your local repo.

Lets try this out. Go back to [I2SL Onboarding repository](https://github.com/I2SL/Onboarding) and click the 'edit' pencil button (pencil) for the repository README.md. In the section titled 'Members who Completed Lesson 1' insert your name with a ✅ next to it. Then scroll down and click 'commit changes'. This is basically doing `git commit` and `git push` but on the server's end.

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


This concludes Lesson 1! We'll see you in Lesson 2. ✌️  


# OPTIONAL

The following sections introduce more advanced git functionalities that you can incorporate into your workflow.

## Branching and Merging
[Git branching and merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)

The next functionality of git that we will explore is branching

## Checking Out Heads

## Handling Merge Conflicts