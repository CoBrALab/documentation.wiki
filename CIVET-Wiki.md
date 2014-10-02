[CIVET](http://www.bic.mni.mcgill.ca/ServicesSoftware/CIVET) is software for computing cortical surfaces and thickness maps from T1 images. 

### Logging in to the compute node

At the CIC, we run CIVET on our compute nodes.  To log in, use the ssh command and identify the number of the machine you wish to access.  There are 10 of these, numbered 01-10.  Pick any machine you like!
```shell
> ssh -Y cicusername@ciccs01 
```
The -Y option allows for graphics usage on the compute node (e.g. viewing a surface).  You will be asked to enter your password to access the compute server.  

### Loading modules from the quarantine

CIVET requires certain software packages in order to run.  These packages are loaded into modules.  When you first access the compute node:
```shell
> module list
Currently Loaded Modulefiles:
   1) quarantine
```

This shows that only the quarantine module is loaded, which contains some basic software.  In order to run CIVET, you will need to load some additional modules using the following command:
```shell
> module load gcc/4.1.2
> module load anaconda/2.0.1
> module load SGE-extras/1.0
> module load CIVET/1.1.10
> module load CIVET-extras/1.0
> module list
Currently Loaded Modulefiles:
  1) quarantine         2) gcc/4.1.2          3) anaconda/2.0.1     4) SGE-extras/1.0     5) CIVET/1.1.10       6) CIVET-extras/1.0
```

### Setting up your folders and files

CIVET has a required folder structure and naming convention for your input files.  Make a folder in which you will run CIVET.  cd into your project folder and make input and output folders.
```shell
> mkdir civet_example
> cd civet_example
> mkdir input
> mkdir output
```

Your input folder is where you will place all your images.  For now, your output folder is empty.

CIVET requires that your files be names according to the following convention:
prefix_ID_t1.mnc, where prefix is a string determined by you.  It is a good idea to use a prefix that is at least somewhat meaningful.  ID is an identifier, and should be unique for each input image.  To get the correct naming convention, you may use standard bash commands, or you may use the civet_rename_inputs helper script:
```shell
> ls input/
002_S_0559.mnc

> civet_rename_inputs input/ ADNI
> ls input/
ADNI_002_S_0559_t1.mnc
```

### Setting Options and Creating a job list

Now that your input images are correctly named and your folder structure is setup, it is time to run the CIVET processing pipeline.  This can be done using the civet_make_joblist script (part of the CIVET-extras module), which takes in your input directory, the prefix of your file names, and a set of options in order to make a list of "jobs" or commands which must be run in order to complete the pipeline.
```shell
civet_make_joblist [inputdir] [prefix] -- [options]
```
If you do not specify options, CIVET will run using a default set of options.  The default set of options are:
  - N3-distance 200 
  - lsq12
  - resample-surfaces
  - no-combine-surfaces
  - thickness tlink 20
  - no-VBM
```shell
> civet_make_joblist input/ ADNI > joblist
```

If you wish to run CIVET with options different from the default settings, you must specify them.  Please note that even if you are using the default setting, you should know what options you are putting into the pipeline, as well as have some idea of how they effect output.  Two options which may commonly change are the N3-distance and the 3Tesla option.  The default settings are for 1.5T images, for 3T images the default N3 distance is 50, and there is a requirement to set the 3Tesla flag.  A sample usage of the civet_make_joblist script for 3T images is as follows:
```shell
> civet_make_joblist input/ ADNI -- -N3-distance 50 -lsq12 -resample-surfaces -no-combine-surfaces -thickness tlink 20 -no-VBM -3Tesla > joblist
```

An overview of all available options can be found under the Basic Usage tab of the CIVET website:
http://www.bic.mni.mcgill.ca/ServicesSoftware/CIVET

### Submitting jobs to the compute nodes

Up until this point, we have not yet started the pipeline.  We simply have a file called 'joblist' which is a list of the commands to run CIVET on all of our inputs, using our defined options.  To run each job, we submit them using qbatch.  
```shell
qbatch -N [jobname] [jobsfile] [chunksize] [walltime]
```
qbatch is a type of scheduler which will spread out our jobs across the 240 CPUs we have at our disposal in an efficient manner.  As listed above, qbatch takes in a variety of inputs:
  - jobname: Decide on a name for this set of jobs.  Try for something meaningful that will help you distinguish these jobs from other processing which you may have running simultaneously.
  - jobsfile: A file containing a list of the jobs/commands you want to run, in this case joblist
  - chunksize: An integer, telling qbatch how many CPUs each of our jobs require
  - walltime: An estimate of how much time your jobs require to complete, in hours:minutes:seconds

As mentioned, you should decide on a name for your set of jobs.  Other than that, an appropriate use of qbatch for CIVET is:
```shell
> qbatch -N ADNI_civet joblist 1 8:00:00
```

### What now? Monitoring Jobs and QC

After submitting your jobs, you can use the qstat command to monitor their status. When you qstat, if there is no output it means that your jobs have finished. cd into your output folder and use the ls command to see what is there.  You should expect to find one folder for each of your inputs.  The folders will be named according to the ID of your subjects.

While in your output folder, use the following command to search through the log files for any failures:
```shell
> ls */logs/* | grep fail
```
If this returns nothing, then the pipeline ran to completion for each of your inputs.  In the output folders for each subject, you will find a "verify" image.  This image, a .png file, displays the calculated masks, as well as grey and white matter classification.  Use this image to examine the quality of the CIVET output.

###Compute the average surfaces for your output

After you have your output, you can compute the average surfaces of each hemisphere using the `average_surface` command.  
```shell
> average_surfaces lh_average.obj none none 2  /remotescratch/civet-course/complete/output/*/surfaces/ADNI_*_gray_surface_rsl_left_81920.obj
```

