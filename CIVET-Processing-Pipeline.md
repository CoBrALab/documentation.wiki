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

 - `module load IVET/1.1.12`
 - `module load gcc/4.1.2 CIVET/1.1.10`

### CIVET helper scripts

In addition to the stock CIVET software, we also provide helper scripts via the `CIVET-extras` module:

    module load CIVET-extras/1.0

Helper scripts include: 
  - `civet_rename_inputs` to help name your input T1s to follow the CIVET naming convention
  - `civet_make_joblist` to help prepare a list of CIVET jobs to run on a cluster

Use the `--help` option to find out more about how to use each program. 