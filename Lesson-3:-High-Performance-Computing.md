## I<sup>2</sup>SL computing cluster
## Accessing and interacting with the cluster
## Submitting jobs to the cluster


You can also list the cluster nodes with :
```
pbsnodes
```

EXAMPLo "PBS_JOBID         = $PBS_JOBID (job Id : 123.dhs)";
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


#!/bin/bash
# Start script with a new shebang

#PBS -N JobName
# Name of the job

#PBS -j oe
# Fuse stdout and stderr (recommended)


#PBS -d .
# Execute the following script from here (strongly recommended).
# Note that you can specify any path you want instead of '.'.
# If this option is not specified, the script will be executed by default in the user home directory.

#PBS -l nodes=1:ppn=8
# The number of nodes requested for the job (here =1) and the number of core per node (here =8).
# Job requesting multiple nodes must be developed around MPI or a similar framework.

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
matb-mt "fprintf('Hello Multi-Threaded World.\n')"
# You can also user variables describing the job in this script :
echo "PBS_JOBID            = $PBS_JOBID (job Id : 123.dhs)";
echo "PBS_JOBNAME          = $PBS_JOBNAME (job name : JobName)";
echo "PBS_ARRAYID          = $PBS_ARRAYID (task id, only defined if this job is an array)";
echo "PBS_NODEFILE         = $PBS_NODEFILE (name of the file containing all the hosts allocated for this job)";
echo "PBS_NP               = $PBS_NP (total number of execution slots for the job = number of nodes times number of cores per node)";
echo "PBS_NUM_PPN          = $PBS_NUM_PPN (number of cores requested, per node)";
```

You can find more information about submission option in the official documentation at :
http://docs.adaptivecomputing.com/torque/4-1-3/Content/topics/2-jobs/jobSubmission.htm

Once written, for example in myScript.sh, you can submit the job via :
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
lab-mt "fprintf('Hello Multi-Threaded World.\n')"

# You can also user variables describing the job in this script :
echo "PBS_JOBID            = $PBS_JOBID (job Id : 123.dhs)";
echo "PBS_JOBNAME          = $PBS_JOBNAME (job name : JobName)";
echo "PBS_ARRAYID          = $PBS_ARRAYID (task id, only defined if this job is an array)";
echo "PBS_NODEFILE         = $PBS_NODEFILE (name of the file containing all the hosts allocated for this job)";
echo "PBS_NP               = $PBS_NP (total number of execution slots for the job = number of nodes times number of cores per node)";
echo "PBS_NUM_PPN          = $PBS_NUM_PPN (number of cores requested, per node)";
```

EXAMPLES
=====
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

