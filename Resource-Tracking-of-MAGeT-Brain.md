Use this file to track the required resources for various file sizes/types running through MAGeT brain

Goal is to use this info to create a guide which can advise how much walltime and/or memory you should be requesting, instead of trying standard parameters and retrying after a fail.

Each time you run MAGeT, add the following info for your files

1. Date of your run
2. Your name
3. Number of atlases, templates, subjects
4. 1.5T/3T/other?
5. Was the run successful?
6. mincinfo statistics

```shell
> mincinfo $file
file: test.mnc
image: signed__ short -32768 to 32767
image dimensions: zspace yspace xspace
    dimension name         length         step        start
    --------------         ------         ----        -----
    zspace                    120          1.3     -49.9207
    yspace                    256      -0.8594      140.641
    xspace                    256      -0.8594      110.156
```
Key info we are looking for here is the length and step size of each dimension.  Longer dimensions, as well as shorter step sizes correspond with an increase in file size and in increase in expected resource requirements.  If your file sizes vary throughout your subject set, please try and add info for a representative range of your file sizes (eg. mincinfo small.mnc, mincinfo medium.mnc, mincinfo large.mnc)

7. Resources Used - Using the log files, we can get some info on the resources your job consumed.  While in your project folder, `cd` into the `logs/` folder and have a look at what is there.
```shell
> ls
input logs output
> cd logs
> ls
mb_templatelib_2014-09-22T00:01:19.217268_0.o25095098
mb_voting_2014-09-29T15:54:44.348703_0.o25189840
```
You should see a number of log files corresponding to the different stages of MAGeT Brain - building the template library and voting.

Using `less`, `more`, `vi`, e.t.c., you can view the text in the log files.  Towards the bottom of the file, you will find a summary of the resources the job used.  It should look something like this:
```shell
Begin PBS Epilogue Mon Sep 22 00:33:27 EDT 2014 1411360407
Job ID:         25094700.gpc-sched-ib0
Username:       patelmo6
Group:          mchakrav
Job Name:       mb_templatelib_2014-09-21T23:40:37.569962_9
Session:        22497
Limits:         neednodes=1:ppn=8,nodes=1:ppn=8,walltime=06:00:00
Resources:      cput=05:24:20,mem=8708608kb,vmem=14792356kb,walltime=00:52:18
Queue:          batch_ib
Account:                
Nodes:  gpc-f126n080-ib0
Killing leftovers...

End PBS Epilogue Mon Sep 22 00:33:28 EDT 2014 1411360408
```

From the above info, we can see that this job used 52 minutes of walltime, and approximately 9gb of memory.  That is the key info we are looking for.  Adding the job name would also be helpful, that way we can try and have a look at the specific log file if needed.  It would also be helpful if you add the above info for both a `mb_templatelib` job and a `mb_voting job`.

We also need to know how many processors you assigned to each stage.  MAGeT contains options to adjust this (`--stage-templatelib-procs`, `--stage-voting-procs`, and `-j`).  If you set any of these, add this info.

For example:


### 2014-10-09 Raihaan Patel

1 atlas, 21 templates, 100 subjects

3T

Run was successful. Yay.

```
file: test.mnc
image: signed__ short -32768 to 32767
image dimensions: zspace yspace xspace
    dimension name         length         step        start
    --------------         ------         ----        -----
    zspace                    120          1.3     -49.9207
    yspace                    256      -0.8594      140.641
    xspace                    256      -0.8594      110.156

mb_templatelib
Job Name:       mb_templatelib_2014-09-21T23:40:37.569962_9
Limits:         neednodes=1:ppn=8,nodes=1:ppn=8,walltime=06:00:00
Resources:      cput=05:24:20,mem=8708608kb,vmem=14792356kb,walltime=00:52:18

mb_voting
Job Name:       mb_voting_2014-09-21T23:40:37.569962_90
Limits:         neednodes=1:ppn=8,nodes=1:ppn=8,walltime=08:00:00
Resources:      cput=31:51:36,mem=10078632kb,vmem=19299204kb,walltime=03:24:01
```