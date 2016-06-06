Running MATLAB batch jobs is the best way to utilize the cluster, as it allows for flexible scheduling and is much easier to manage multiple jobs at the same time, when compared to ``qlogin``

Your goal when producing MATLAB scripts for the cluster is to ensure your job requires no interactivity and no displays (such as using ``plsbatch``)

Furthermore, you should attempt to breakup your work into the smallest independent pieces you can, i.e. if you have a MATLAB script that runs 5 analysis runs where each run in no way needs the outputs of the others, you should break up that script into 5 individual scripts.

Consider a simple PLS batch matlab script:
```MATLAB
%mybatchjobs.m
%Setup a parallel pool to make matlab faster
matlabpool open local
%Run my analysis
plsbatch input1.mat
plsbatch input2.mat
plsbatch input3.mat
plsbatch input4.mat
plsbatch input5.mat
```

If each of the inputN.mat files is an independent run, instead you could create several files:
```MATLAB
%mybatchjob1.m
%Setup a parallel pool to make matlab faster
number_of_cores=12;
d=tempname(); %get a temporary location;
mkdir(d);
cluster = parallel.cluster.Local('JobStorageLocation',d,'NumWorkers',number_of_cores);
matlabpool(cluster,number_of_cores);
%Run my analysis
plsbatch input1.mat
```

```MATLAB
%mybatchjob2.m
%Setup a parallel pool to make matlab faster
number_of_cores=12;
d=tempname(); %get a temporary location;
mkdir(d);
cluster = parallel.cluster.Local('JobStorageLocation',d,'NumWorkers',number_of_cores);
matlabpool(cluster,number_of_cores);
%Run my analysis
plsbatch input2.mat
```

etc for each job.

Now with individual MATLAB scripts, we can submit these to the cluster using ``qbatch``

We need a job list for ``qbatch``, we provide it with a MATLAB command-line call to run each of the scripts.

``myjobs``
```sh
matlab -nodisplay -nosplash -nodesktop -r "run('./mybatchjob1.m')"
matlab -nodisplay -nosplash -nodesktop -r "run('./mybatchjob2.m')"
matlab -nodisplay -nosplash -nodesktop -r "run('./mybatchjob3.m')"
matlab -nodisplay -nosplash -nodesktop -r "run('./mybatchjob4.m')"
matlab -nodisplay -nosplash -nodesktop -r "run('./mybatchjob5.m')"
```

Each of these lines runs just the script for one analysis.

Finally, we setup our environment and submit our job:
```
> module load MATLAB/R2012a
> module load PLS
> module load qbatch
> qbatch myjobs
```

This would submit each job to the cluster, assigning it 1 CPU and 1.75GB of RAM. Your jobs are likely to be bigger than that, and could benefit from more CPUs, to request more:
```
> qbatch --ppj 12 myjobs
```

This would request 12 CPUs and 12*1.75GB of RAM. MATLAB is licence-restricted to no more than 12 CPUs, but any value between 1 and 12 is allowable.