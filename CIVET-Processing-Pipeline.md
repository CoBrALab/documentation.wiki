[CIVET](http://www.bic.mni.mcgill.ca/ServicesSoftware/CIVET) is software for computing cortical surfaces and thickness maps from T1 images. 

### Loading a CIVET version from the quarantine

Depending on which version of CIVET you want you use, you will need to run one of the following: 

 - `module load CIVET/1.1.12`
 - `module load gcc/4.1.2 CIVET/1.1.10`

### CIVET helper scripts

In addition to the stock CIVET software, we also provide helper scripts via the `CIVET-extras` module:

    module load CIVET-extras/1.0

Helper scripts include: 
  - `civet_rename_inputs` to help name your input T1s to follow the CIVET naming convention
  - `civet_make_joblist` to help prepare a list of CIVET jobs to run on a cluster

Use the `--help` option to find out more about how to use each program. 