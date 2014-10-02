[CIVET](http://www.bic.mni.mcgill.ca/ServicesSoftware/CIVET) is software for computing cortical surfaces and thickness maps from T1 images. 

### Logging in to the compute node

At the CIC, we run CIVET on our compute server.  To log in, use the ssh command and identify the number of the machine you wish to access.  There are 10 of these, numbered 01-10.  Pick any machine you like!
```shell
> ssh -Y cicusername@ciccs01 
```
The ``-Y`` option allows for graphics usage on the compute node (e.g. viewing a surface).  You will be asked to enter your password to access the compute server.  

### Loading modules from the quarantine

CIVET requires certain software packages in order to run.  These packages are loaded into modules.  When you first access the compute server:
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

Your ``input`` folder is where you will place all your images.  For now, your ``output`` folder is empty.

CIVET requires that your files be named according to the following convention:
``prefix_ID_t1.mnc``, where prefix is a string determined by you.  It is a good idea to use a prefix that is at least somewhat meaningful.  ID is an identifier, and should be unique for each input image.  To get the correct naming convention, you may use standard bash commands, or you may use the ``civet_rename_inputs`` helper script:
```shell
> ls input/
002_S_0559.mnc

> civet_rename_inputs input/ ADNI
> ls input/
ADNI_002_S_0559_t1.mnc
```

### Setting parameters and making a jobslist

Now that your files are correctly named, and the correct folders are created, it is time to run the CIVET pipeline.  The ``civet_make_joblist`` script (part of the CIVET-extras module) takes in your input directory, prefix, and a set of options and creates a list of "jobs" or commands which must be run in order to complete CIVET.
```shell
civet_make_joblist [inputdir] [prefix] -- [-options] > joblist
```
If you do not specify any options, the script will automatically assign a default set of options for the pipeline.  The default options are: ``-N3-distance 200 -lsq12 -resample-surfaces -thickness tlink 20 -no-combine-surfaces -no-VBM``
```shell
> civet_make_joblist input/ ADNI > joblist
```

### CIVET helper scripts

In addition to the stock CIVET software, we also provide helper scripts via the `CIVET-extras` module:
```shell
> module load CIVET-extras/1.0
```
Helper scripts include: 
  - `civet_rename_inputs` to help name your input T1s to follow the CIVET naming convention
  - `civet_make_joblist` to help prepare a list of CIVET jobs to run on a cluster

Use the `--help` option to find out more about how to use each program. 