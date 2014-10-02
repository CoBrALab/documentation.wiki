[CIVET](http://www.bic.mni.mcgill.ca/ServicesSoftware/CIVET) is software for computing cortical surfaces and thickness maps from T1 images. 

### Logging in to the compute node

At the CIC, we run CIVET on our compute server.  To log in, use the ssh command and identify the number of the machine you wish to access.  There are 10 of these, numbered 01-10.  Pick any machine you like!
```shell
> ssh -Y cicusername@ciccs01 
```
The -Y option allows for graphics usage on the compute node (e.g. viewing a surface).  You will be asked to enter your password to access the compute server.  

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