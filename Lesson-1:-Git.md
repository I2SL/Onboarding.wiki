# Introduction
In this lesson you'll be introduced to Git - an invaluable version control software that will support the development of your project codebase. We'll be exploring several key functionalities of Git and how to make use of them with some basic commands. Whether you are collaborating on a project or working independently, this will be an important skill to incorporate into your workflow.

# What is version control?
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

# Commits
The repository you just cloned now exists in two places:

1) on your machine (local repo)
2) on github's servers (remote repo)

The whole point of doing this is so that you can work on your local repo and 'push' (submit) changes to the shared remote repo. 
So lets do that. In your bash command line, enter the 'Onboarding' directory and navigate to the folder titled 'member_bios' by executing

```
cd Onboarding/member_bios
```

Once here, we'll make a new file called '<firstname>_<lastname>.txt' (e.g. 'john_doe.txt') with your name in it by running the command,
```
nano <firstname>_<lastname>.txt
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

![untracked_bio](https://user-images.githubusercontent.com/27661861/200972953-e9e1d520-9702-425a-885a-94735a5171bc.JPG)

This means that git has seen the new file but it is not tracking it. That is, git has not been told yet that this a file we want to apply version-control to and include in the remote repo. So lets add it to the list of things git needs to track by entering your filename in the command.

```
git add member_bios/<firstname>_<lastname>.txt
```

So far, we've just told git to track this file - also called 'staging' the file for a 'commit'. A commit can be thought of as a checkpoint in the version history of the repo, kind of like a video game. If you die in a video game level then you respawn at the checkpoint. A commit is similar in that it serves as a save point for the repo that you can jump back to. By placing commits along the way of your project's codeabse development, you can choose to revert to past versions of the repo. This is particularly useful when you make a change that breaks the code but you don't know why. To 'commit' the changes you've just made to the onboarding repo with your bio text file, enter

```
git commit -m "<Your commit message here>"
``` 

Commit messages should provide a brief description of the change you've made, for instance 
```
git commit -m "added <firstname> <lastname>'s bio"
```


# Branching
# Merge Conflicts