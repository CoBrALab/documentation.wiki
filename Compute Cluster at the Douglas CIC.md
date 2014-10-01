In addition to the workstations available at the CIC, we also provide a large compute cluster, consisting of 10 compute servers with 24 CPUs and 48 GiB of RAM. These compute servers are intended to be used for long running processing jobs. The compute nodes are managed by a scheduling system (SGE/OGE) in order to distribute the load across the machines, and to provide fair access to the machines.

In order to use these compute servers, users must develop their analysis pipelines into a form where they can be run without intervention. The pipeline should also be broken up into as many small independent steps as possible in order to take advantage of the many CPUs available in the compute cluster. The exact process by which this is done will vary based on the tools you are using to process your data. If you need help, see your friendly neighbourhood Research Computing Associate for advice.

Once you have your pipeline arranged in such a way that it can be run without intervention, you will then need to decide how to submit the analysis job to the compute cluster.

### Single Job Submission
Submitting a single job to the compute cluster is handled via the `qsub` command:

```shell
> qsub -V -j yes -cwd -b ./mypipeline -- <mypipeline arguments here>
Your job nnnn ("mypipeline") has been submitted
```
If your pipeline is self-contained (such as a big MATLAB script) this is the quickest way to start using the cluster. You can now log out of the machine and leave, and the job will be scheduled and run, and you can collect the results later.

### Multiple Job Submission
If you wish to run your analysis pipeline on a number of subjects/datafiles/databases you could just submit your jobs with your own ``for`` loop in the shell, however since this is a common scenario, we provide a tool to assist.
```shell
> module load SGE-extras/1.0
```
The tool ``qbatch`` in the SGE-extras module is a simple submission tool, which accepts a list of commands from a file and submits them to the scheduler with appropriate defaults.

```shell
> qbatch
Usage: qbatch [options] <task_list> <chunk_size> <walltime> 
    eg.     qbatch jobs 50 03:00:00
> cat jobs
./mypipeline file1.mnc --myoptions 
./mypipeline file2.mnc --myoptions
./mypipeline file3.mnc --myoptions
./mypipeline file4.mnc --myoptions
> qbatch -N mypipelinejobs jobs 1 08:00:00
Your job nnnn ("mypipelinejobs") has been submitted
Your job nnnn ("mypipelinejobs") has been submitted
Your job nnnn ("mypipelinejobs") has been submitted
Your job nnnn ("mypipelinejobs") has been submitted
```
``qbatch`` supports naming your jobs (``-N <myname>``), chunking them into groups (``<chunk_size>``) (best choice is usually 1) and specifying how long they will run (``<walltime>``), to stop the job in case it runs away.

### Jobs with different stages
If you have jobs with different stages where the next stage requires the parallel steps to have been completed the scheduler supports specifying dependencies for jobs, see your friendly neighbourhood Research Computing Associate to discuss how to handle this.

### Monitoring jobs
Job status can be monitored using the ``qstat`` command. It will list jobs in the running `r`, queued `q` state. An empty result from ``qstat`` indicates that you have no jobs running or queued.