# Introduction
The I<sup>2</sup>SL computing cluster is a valuable tool at your disposal for running computationally intensive tasks that can be distributed over multiple computers. Some examples use cases include:
- running several instances of the same program with different input parameters (e.g. parameter scans)
- generating synthetic datasets
- training neural networks

Each computing node in the cluster is outfitted with a GPU which enable one to quickly execute parallelizable operations (like matrix multiplies). The whole point of clusters is to reduce the time spent waiting for programs to terminate. In this lesson, we'll go over the basics for how to work with cluster.

# Creating a Profile
Email the lab member in charge of maintaining the cluster (Jacob Trzaska as of 2022) asking them to make a user for you. 
They will reply with a username and temporary password. 

# Connecting to the Cluster
The cluster is managed by a remote machine which we interact with through a terminal. If your local machine (laptop) has internet, you can connect to this machine using a Secure Shell Protocol (SSH). To do so, you will need to install an SSH client such as [PuTTy](https://www.putty.org/) if you don't have one already. 

Once installed, open a PuTTy session and fill the following fields. 
```
HostName:          dhs.i2sl.optics.arizona.edu
Port:              22
Connection type:   SSH
```

Once the connection has been established, login to your account with the username and temporary password sent to you. Enter the command `passwd` to change your password as soon as possible. In your home directory, there is a README file that briefly gives you idea on how to use the cluster, though most of its content is described here.

The cluster runs on the Linux OS so navigating the terminal involves the same commands as Git. Below are a list of basic commands that you might find useful. More advanced commands can easily be found from a quick google search.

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

# Transferring Files

To transfer files between the lab cluster and your local machine we recommend downloading [WinSCP](https://winscp.net/eng/index.php) (for Windows machines only). This software offers a GUI wherein you can simultaneously look at the files on your local machine and on the cluster. Transferring files becomes as simple as dragging and dropping. 

ALternatively, your PuTTY installation automatically provides a supporting application called PuTTY Secure Copy client `pscp.exe`. This is a command line application that will allow us to transfer files to and from the cluster and your local machine. 

To transfer files from your computer to the cluster, open a terminal on your computer and type in the command:
```
pscp -P 22 username@dhs.i2sl.optics.arizona.edu:/
```

To transfer files from the cluster to your computer, open a terminal on your computer and type in the command:
```
pscp -P 22 username@dhs.i2sl.optics.arizona.edu:/
```



# Writing Shell Scripts for Task Automation

In this section, we will walk through how to write a shell script. A shell script is essentially a series of terminal commands that you can execute by calling the script. The advantage of writing these scripts is that you don't have to re-type the same set of commands every time you want to perform a certain task. Also your bash scripts can include variables, conditionals, and loops which can be very helpful. This youtube tutorial on [writing bash scripts](https://www.youtube.com/watch?v=PPQ8m8xQAs8) is another great resource that goes into more extensive details with examples.

## Hello World
Determine which bash interpreter is running on the terminal by entering the command
```
bash which
```
You should see an output like `usr/bin/bash`. This will be necessary for telling the computer which interpreter it should use to read our shell scripts. 

To make a shell script, navigate to the desired directory in which you want the script to be saved. Then make and open the script in the [nano text editor](https://www.nano-editor.org/) by running the command,

```
nano myScript.sh
```

Now you are editing contents of the shell script. We must start every script with the proper *shebang* - the first line in the script prefixed by #! that tells our computer which interpreter to run on the text that follows. Your first line should be  whatever you saw when you ran `bash which`, likely 

```
#!/usr/bin/bash
```
Lets make a simple HelloWorld program by adding the line 
```
echo "Hello World!"
```
Press `ctrl + X` to exit nano. It will ask if you want to save so press `Y` for yes. Now that we're back in the terminal we'll run the shell script with
```
bash myScript.sh
```

Congrats! You just wrote your first bash script!😄 

## Variables
Variables can be instantiated and used elsewhere in the script by prepending a $ before the variable name. For example,
```
#!/usr/bin/bash

name="Fido"
echo "Hi $name, it is nice to meet you!"
```
Running this script outputs
```
Hi Fido, it is nice to meet you!
```
## Positional Arguments
Positional arguments are ones that you may pass into the bash script when you run it
```
#!/usr/bin/bash

name=$1
haircolor=$2
flavor=$3

echo "Hi! I'm $name, I have $haircolor hair, and my favorite ice-cream is $flavor."
```
If we run this shell script from the terminal, we can pass positional arguments in as follows
```
bash myScript.sh "Fido" "brown" "plum"
```
Running this outputs
```
Hi! I'm Fido, I have brown hair and my favorite ice-cream is plum.
```

## Assigning Function Outputs
To assign a variable to the output of a function, bash requires that we wrap the function with the syntax `$(...)`. For example, the script below assigns the output of the `whoami` function to the variable `myname` and prints the variable.
```
#!/usr/bin/bash
myname=$(whoami)
echo = "$myname"
```
## Arithmetic, Comparative, and Boolean Operators

See this article for a [list of basic unix operators](https://www.tutorialspoint.com/unix/unix-basic-operators.htm)

## Conditionals
You can also execute conditional logic in your shell script using the form
```
if [ conditional ]
then
    commands
else
    commands
fi
```

Here's an example script
```
#!/usr/bin/bash

# instantiate a couple variables for comparing
a=10
b=20

if [ $a -gt $b ]
then
    echo "a > b"
elif [ $a == $b ]
then
    echo "a and b are equal"
else
    echo "a < b"
fi

```
It is critical that the conditional expressions be inside square braces with spaces around them, for example `[ $a == $b ]` is correct whereas, `[$a==$b]` is incorrect.


## Loops

### For-Loops
Here are some examples of for-loops
```
#!/usr/bin/bash

# ----------
# EXAMPLE 1:
# ----------

# loop over numbers in a range
for i in {1..10};
do
    echo $i
done

# ----------
# EXAMPLE 2:
# ----------

# instantiate an array
myArray=('shell' 'scripts' 'are' 'love')

# loop over elements in the array
for i in ${myArray[@]};
do
    echo $i
done
```

Check out this article with [more information on for-loops](https://opensource.com/article/18/5/you-dont-know-bash-intro-bash-arrays).

### While-Loops
Here are some examples of while-loops

```
#!/usr/bin/bash

counter=10
target=20

while [ $counter -le $target ]
do
    diff=$(( $target - $counter))
    echo "the difference is now $diff"
    counter=$(($counter + 1))
done



```
Check out this article with [more information on while-loops](https://www.cyberciti.biz/faq/bash-while-loop/).





# Cluster Architecture

The cluster currently consists of :
- 9 CPU nodes (64 cores, 256GB RAM, 1.5TB SSD, 3.2TB HDD in RAID0, 10Gb/s link)
- 10 GPU nodes (64 cores, 256GB RAM, 1.8TB SSD in RAID0, 4x NVidia P100 with 16GB NVRAM each, 10Gb/s)
- 2 NAS (72TB each, 40Gb/s).

Hostname convention :
- cpu-%d-%02d : CPU nodes (cpu-0-01, cpu-0-02, ...)
        - cpu-%d-%02d : GPU nodes (gpu-0-00, gpu-0-01, ...)

# Data Access

The scratch space of every machine is available from each machine in /shared, with the following structure :
```
/shared/SharedData-0            # Scratch space on NAS 0.
/shared/SharedData-1            # Scratch space on NAS 1.
/shared/<hostname>/SSD[1-9]     # Scratch space on node <hostname>, SSD.
/shared/<hostname>/HDD[1-9]     # Scratch space on node <hostname>, HDD.
```
 For instance :
```
/shared/cpu-0-05/hdd1           # HDD space #1 on cpu-0-05.
/shared/gpu-0-07/ssd1           # SSD space #1 on gpu-0-07.
```
Note that the directories might not be visible in /shared and will only be accessible once requested (after blindly using cd).

# Submitting Jobs

The users can submit jobs to the PBS Torque/Maui scheduler queue by first writing a job script with the following structure :
```
#!/bin/bash
# It is recommended to always start the script with the appropriate shebang!

# We then instruct the scheduler on the requirements for this particular job.
# Note that all these special directive must start with '#PBS'.

#PBS -N JobName
# Name of the job

#PBS -j oe
# Fuse stdout and stderr (recommended).

#PBS -d .
# Execute the following script from here (strongly recommended).
# Note that you can specify any path you want instead of '.'.
# If this option is not specified, the script will be executed by default in the user home directory.

#PBS -l nodes=1:ppn=8
# The number of nodes requested for the job (here =1) and the number of core per node (here =8).
# Job requesting multiple nodes must be developped around MPI or a similar framework.

#PBS -l walltime=11:22:33
# The wall-time for the job, or the maximum amount of time the job will take to complete
# (here =11 hours, 22 minutes and 33 seconds).
# The default is one hour. After that, the job is terminated

#PBS -l mem=32GB
# The total amount of memory needed for the job, across all the nodes.
# The following suffixes are allowed : B, KB, MB, GB, TB.

#PBS -W x=GRES:nvgpu@1
# Request GPU resources (here =1GPU).

#PBS -t 1-16
# Submit an array of tasks instead of a single one.

#PBS -t 1-16%4
# Submit an array of tasks and limit the number of concurrent executions (to 4 here).

#PBS -l host=cpu-0-03+cpu-0-05+cpu-0-07
# To run the job on specific nodes (optional).

#PBS -m abe -M username@host.domain.com
# Sends you job status reports when your job starts (b), aborts (a), and/or finishes (e).

# The command to run, for instance for single threaded Matlab :
matlab "fprintf('Hello World.\n')"

# For multi-threaded matlab :
matlab-mt "fprintf('Hello Multi-Threaded World.\n')"


# You can also use variables describing the job in this script :

echo "PBS_JOBID            = $PBS_JOBID (job Id : 123.dhs)";
echo "PBS_JOBNAME          = $PBS_JOBNAME (job name : JobName)";
echo "PBS_ARRAYID          = $PBS_ARRAYID (task id, only defined if this job is an array)";
echo "PBS_NODEFILE         = $PBS_NODEFILE (name of the file containing all the hosts allocated for this job)";
echo "PBS_NP               = $PBS_NP (total number of execution slots for the job = number of nodes times number of cores per node)";
echo "PBS_NUM_PPN          = $PBS_NUM_PPN (number of cores requested, per node)";
```

You can find more information about submission option in the official documentation at :
http://docs.adaptivecomputing.com/torque/4-1-3/Content/topics/2-jobs/jobSubmission.htm

One written, for example in myScript.sh, you can submit the job via :
```
qsub < myScript.sh
```

Track it with :
```
qstat
qstat -a
qstat -an
qstat -f 123.dhs
```

The job status are :
- Q : queued.
- R : Running.
- C : Completed.

If it is a job-array :
```
qstat -at
qstat -atn
qstat -f 123[].dhs
qstat -f 123[1].dhs
```

You can also list the cluster nodes with :
```
pbsnodes
```

Finally, you can kill jobs with
```
qdel *JOBID*
```

## EXAMPLES
A simple job :
```
#!/bin/bash
#PBS -N TestJob
#PBS -j oe
#PBS -d .
#PBS -l nodes=1:ppn=1
#PBS -l mem=256MB
#PBS -l walltime=00:01:00
matlab "fprintf('Hello World from job %s.\n', getenv('PBS_JOBID'));"
```

A job requesting a GPU :
```
#!/bin/bash
#PBS -N TestGPUJob
#PBS -j oe
#PBS -d .
#PBS -l nodes=1:ppn=1
#PBS -l mem=1GB
#PBS -W x=GRES:nvgpu@1
#PBS -l walltime=00:01:00
# Note that you will have to choose which GPU to use on the machine (find which GPU is available).
# If Kartet is available to you :
$KARTET_PATH/Tests/PerformanceTest/kartetPerformanceTestDevice
```

A job-array :
```
#!/bin/bash
#PBS -N TestJobArray
#PBS -j oe
#PBS -d .
#PBS -l nodes=1:ppn=1
#PBS -l mem=256MB
#PBS -l walltime=00:01:00
#PBS -t 1-16
matlab "fprintf('Hello World from task %s, in job %s.\n', getenv('PBS_ARRAYID'), getenv('PBS_JOBID'));"
```

## Running Matlab from the Cluster Terminal

Running Matlab on the Cluster (with and without interactivity)

The installation that gets run on the cluster is located at:

`/opt/Matlab2017A/bin/glnxa64/MATLAB`

When we call 'matlab' from the command line in the cluster terminal, we are implicitly running

`/opt/Matlab2017A/bin/glnxa64/MATLAB -nodisplay -c '1713@matlab.license.arizona.edu' -r "YOUR SCRIPT HERE"`

