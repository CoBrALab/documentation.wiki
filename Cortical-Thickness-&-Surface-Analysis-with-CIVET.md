[CIVET](http://www.bic.mni.mcgill.ca/ServicesSoftware/CIVET) is software for computing cortical surfaces and thickness maps from T1 images. 

Depending if you are using CIC or Scinet, follow the instructions.

## Logging in to a workstation
### CIC

At the CIC, we run CIVET on our compute nodes, which you can submit jobs to using a CIC workstation  To log in, use the ssh command to access a workstation (01-10).  Pick any machine you like.
```shell
> ssh -Y cicusername@cicws01
```
The -Y option allows for graphics usage on the compute node (e.g. viewing a surface).  You will be asked to enter your password to access the compute server.  

### Scinet

In Scinet, log in and access a node:

```
$ ssh username@login.scinet.utoronto.ca
$gpcdev
```
## Loading modules from the quarantine
### CIC

CIVET requires certain software packages in order to run.  These packages are loaded into modules.  When you first access the compute node:
```shell
> module list
Currently Loaded Modulefiles:
   1) quarantine
```

This shows that only the quarantine module is loaded, which contains some basic software.  In order to run CIVET, you will need to load some additional modules using the following command:
```shell
module load anaconda/2.3
module load SGE-extras/1.0
module load CIVET/1.1.12
module load CIVET-extras/1.0
module list
Currently Loaded Modulefiles:
  1) quarantine    2) anaconda/2.3      3) SGE-extras/1.0      4) CIVET/1.1.12       5) CIVET-extras/1.0
```

### Scinet

CIVET requieres only the CIVET/1.1.12 module

`$ module load CIVET/1.1.12`

### Setting up your folders and files (same for CIC & Scinet)

CIVET has a required folder structure and naming convention for your input files.  Make a folder in which you will run CIVET.  cd into your project folder and make input and output folders.
```shell
> mkdir civet_example
> cd civet_example
> mkdir input
> mkdir output
```

Your input folder is where you will place all your images.  Populate your input folder with the images you wish to process. _The following command only applies to individuals taking the CIC CIVET course.  In other cases, you are responsible for populating your input folder on your own._

```shell
> cp /data/scratch/civet-course/complete/images/*mnc input/
```

For now, your output folder is empty.

CIVET requires that your files be named according to the following convention:
``prefix_ID_t1.mnc``, where prefix is a string determined by you.  It is a good idea to use a prefix that is at least somewhat meaningful.  ID is an identifier, and should be unique for each input image, and should be the same as the subject ID used elsewhere in your study.  When performing your statistical analysis, you will find it very useful if the ID of each image is also found identical to the ID column of your demographic spreadsheet.  To get the correct naming convention, you may use standard bash commands, or you may use the ``civet_rename_inputs`` helper script:
```shell
> ls input/
002_S_0559.mnc

> civet_rename_inputs input/ ADNI
> ls input/
ADNI_002_S_0559_t1.mnc
```

Some helpful bash commands:

Truncate filename to a certain number of characters (before filename extension). Example:
PING_P1693_389572_34712.mnc becomes PING_P1693.mnc, where {10} will preserve the first 10 characters. 
```
rename 's/^(.{10}).*(\..*)$/$1$2/' *
```
Add characters to the end of the filename before the extension. Example: PING_P1693.mnc becomes PING_P1693_t1.mnc.
```
rename 's/\.mnc$/_t1.mnc/' *mnc
```

## Setting Options and Creating a job list
### CIC

Now that your input images are correctly named and your folder structure is setup, it is time to run the CIVET processing pipeline.  This can be done using the ``civet_make_joblist`` script (part of the CIVET-extras module), which takes in your input directory, the prefix of your file names, and a set of options in order to make a list of "jobs" or commands which must be run in order to complete the pipeline.
```shell
> civet_make_joblist [inputdir] [prefix] -- [options]
```
If you do not specify options, CIVET will run using a default set of options.  The default set of options are:
```
  - N3-distance 200 
  - lsq12
  - resample-surfaces
  - no-combine-surfaces
  - thickness tlink 20
  - no-VBM
```
```shell
> civet_make_joblist input/ ADNI > joblist
```

If you wish to run CIVET with options different from the default settings, you must specify them.  Please note that even if you are using the default settings, you should know what options you are putting into the pipeline, as well as have some idea of how they effect output.  One option which may commonly change is the N3-distance option.  CIVET's N3 is very sensitive to initial conditions, while help recommends "50 for 3T images and 200 for 1.5T images" this does not apply to preprocessed images, and the actual recommendation when the CIVET authors provide help is "try every 25 until CIVET works the way you want." We recommend you start with the smaller numbers.  A sample usage of the civet_make_joblist script for 3T images may be as follows:
```shell
> civet_make_joblist input/ ADNI -- -N3-distance 50 -interp sinc -lsq12 -resample-surfaces -thickness tlink 28.28 -no-combine-surfaces -area-fwhm 56.57 -volume-fwhm 56.57 > joblist
```

An overview of all available options can be found under the Basic Usage tab of the CIVET website:
http://www.bic.mni.mcgill.ca/ServicesSoftware/CIVET1112

### Scinet

Personally, I already have a `civet_run` file that I edit according to my needs.

You can make your own using `touch`:

`$ touch civet_run`

Then open the file in `nano`, copy this, and edit to your own needs:

`$nano civet_run`

```
CIVET_FOLDER=$PWD
PREFIX=addimex                       #MODIFY: your input file name prefix
ID_LIST=${CIVET_FOLDER}/id_list

# generate a list of IDs from the files in the input/ folder
for i in input/*t1.mnc; do
  bn=$(basename $i);
  pf=${bn##${PREFIX}_};
  id=${pf%%_t1.mnc};
  cat <<EOF
CIVET_Processing_Pipeline \
-sourcedir ${CIVET_FOLDER}/input \
-targetdir ${CIVET_FOLDER}/output \
-prefix ${PREFIX} \
-no-granular \
-spawn \
-model icbm152nl_09s \
-N3-distance 50 \
-interp sinc \
-lsq12 \
-resample-surfaces \
-thickness tlink 28.28 \
-no-combine-surfaces \
-area-fwhm 56.57 \
-volume-fwhm 56.57 \
-mean-curvature \
-surface-atlas /scratch/project/m/mchakrav/quarantine/CIVET/1.1.12/build/Linux-x86_64/CIVET-1.1.12/models/AAL_atlas_left.txt /scratch/project/m/mchakrav/quarantine/CIVET/1.1.12/build/Linux-x86_64/CIVET-1.1.12/models/AAL_atlas_right.txt \
-no-VBM \
-run \
$@ \
${id}
EOF
echo $id >> ids
done > job_list
echo
echo "File job_list contains CIVET jobs. Run the following command to run it:"
echo "qbatch -N civet job_list 8 12:00:00 "
echo
```

Once it is created, run it:

`./civet_run`

This will create the `job_list` file to run CIVET in parallel. 

## Submitting jobs to the compute nodes
### CIC

Up until this point, we have not yet started the pipeline.  We simply have a file called ``joblist`` which is a list of the commands to run CIVET on all of our inputs, using our defined options.  To run each job, we submit them using qbatch.  
```shell
qbatch -N [jobname] [jobsfile] [chunksize] [walltime]
```
qbatch is a type of scheduler which will spread out our jobs across the 240 CPUs we have at our disposal in an efficient manner.  As listed above, qbatch takes in a variety of inputs:
  - ``jobname``: Decide on a name for this set of jobs.  Try for something meaningful that will help you distinguish these jobs from other processing which you may have running simultaneously.
  - ``jobsfile``: A file containing a list of the commands you want to run, in this case joblist
  - ``chunksize``: An integer, telling qbatch how many commands per job submission
  - ``walltime``: An estimate of how much time your jobs require to complete, in hours:minutes:seconds

As mentioned, you should decide on a name for your set of jobs.  Other than that, an appropriate use of qbatch for CIVET is:
```shell
> qbatch -N ADNI_civet joblist 1 8:00:00
```

### Scinet

Input this:

`$ qbatch -N civet job_list 8 12:00:00`

### Monitoring Jobs (CIC & Scinet)
After submitting your jobs, you can use the `qstat` command to monitor their status. When you `qstat`, if there is no output it means that your jobs have finished (meaning they ran and finished or they did not run at all and finished quickly). `cd` into your output folder and use the ls command to see what is there.  You should expect to find one folder for each of your inputs.  The folders will be named according to the ID of your subjects.

Use the following command to search through the log files for any failures:
```shell
> grep -i fail logs/*
```
If this returns nothing, then the pipeline ran to completion for each of your inputs.  

### I USED BPIPE (or FSL) AND I HAVE BRAIN MASKS I WANT TO USE IN CIVET.

If you used Bpipe, you will get whole brain masks using BEAsT. BEAsT does a better job than 'mincbet' (CIVET) creating brain masks. If you wish to use them for CIVET, you can provide them as PREFIX_SUBJECT_mask.mnc inside the 'input' folder. For example:

```
> ls input/
addimex_001_t1.mnc
addimex_001_mask.mnc

```

They get used during registration and during some extraction phases. Make sure the 'ids' and 'joblist' files do not include the images, just the subjects' names.

## Quality Control (CIC & Scinet)
In the output folders for each subject, you will find a "verify" image.  This image, a .png file, displays the calculated masks, as well as grey and white matter classification.  Use this image to examine the quality of the CIVET output.

You can copy them in a new folder for visual inspection.

```
$ mkdir QC
$ cp -v output/*/verify/*verify.png QC/
```

Example of the verify:

![](http://i67.tinypic.com/2d00w0.png)

Make sure the last row, which is showing the borders of the cortex, doesn't show big errors.

###Compute the average surfaces for your output

After you have your output, you can compute the average surfaces of each hemisphere using the `average_surface` command.  
```shell
> average_surfaces lh_average.obj none none 2  /data/scratch/civet-course/complete/output/*/surfaces/ADNI_*_gray_surface_rsl_left_81920.obj
```

### Cortical variables available

With CIVET you have the following morphological variables, which are shown in the following file examples:

-Cortical Volume

File example: 

`surfaces/prefix_id_surface_rsl_left_native_volume_40mm.txt`

-Cortical Thickness

File example: 

`thickness/prefix_id_native_rms_rsl_tlink_20mm.txt`

-Cortical Surface Area

File example: 

`surfaces/prefix_id_mid_surface_rsl_left_native_area_40mm.txt`

-Mean Curvature

File example: 

`thickness/prefix_id_native_mc_rsl_20mm_left.txt`

### Statistical Analysis in RMINC
We now move to use RMINC to investigate out output. If you are using Scinet, then you need to have R, Minc-toolkit and RMINC installed in your local computer and download the output from CIVET. From here on the tutorial applies to the use of R in any environment. 

Open up a new terminal in which to use RMINC, and log in to the compute node.  Once logged in, load the required modules.  Use `module avail` to identify the RMINC module in the list of available modules.
```shell
module load R/3.1.1
module load minc-toolkit/1.0.01
module load anaconda/2.0.1
module load pyminc/0.4
module load minc-stuffs/0.1.4^minc-toolkit-1.0.01
module load RMINC/1.2.4.5^minc-toolkit-1.0.01^R-3.1.1 
```

Start R in this new terminal, and load the appropriate libraries:
```shell
> R
R> library (RMINC)
```

In order to investigate the data, you will need a table listing the IDs and associated variables.  For this test, we have a table `/remotescratch/civet-course/complete/civet_ADNI.csv' listing the age, gender, and diagnosis of each of our subjects.  Read this file into R:
```R
R> data <- read.csv('/data/scratch/civet-course/complete/civet_ADNI.csv')
```

Check to make sure the file was read in correctly:
```R
R> names(data)
[1] "ID"     "DX_bl"  "Age"    "Gender" "CIVETQC"
```

As you can see, the names command lists the header of each column in your data table.  You can see all the data in a single column using the `$` operator.  For example, to view ages:
```R
R> data$Age
[1] 79.3 70.7 84.6 73.4 63.6 75.8 90.9 71.8 83.4 76.0 83.3 59.9 77.0 79.7 71.4
[16] 76.5 87.8 84.5 69.5 69.5 72.0 73.5 70.8 78.6 57.1 78.3 72.0 71.5 80.8 76.9
[31] 75.5 76.4 68.5 78.6 85.3 71.3 70.0 84.6 72.9 89.1
```

This example shows Cortical Thickness.

Now we make a column that encodes all of the cortical thickness files from the CIVET output.
Create a new column called data$left_thickness that contains references to all of the files:
```R
R> data$left_thickness <- paste("/data/scratch/civet-course/complete/output/",data$ID, "/thickness/ADNI_",data$ID,"_native_rms_rsl_tlink_28.28mm_left.txt", sep="")
```
Note that if you are investigating surface area rather than cortical thickness, you will be creating a column called data$left_surfaces that contains reference to surface files, using the following command:
```R
R> data$left_surfaces <- paste("/data/scratch/civet-course/complete/output/",data$ID, "/surfaces/ADNI_",data$ID,"_mid_surface_rsl_left_native_area_56.57mm.txt ", sep="")
```
For all subsequent instructions, substitute left_thickness for left_surfaces to perform a surface analysis rather than cortical thickness analysis.

Check your table for the existence of data$left_thickness
```R
R> names(data)
[1] "ID"             "DX_bl"          "Age"            "Gender"        
[5] "QC"             "left_thickness"
```

Check to see that the files were coded correctly by outputting the contents of data$left_thickness
```R
R> data$left_thickness
 [1] "/data/scratch/civet-course/complete/output/002_S_0559/thickness/ADNI_002_S_0559_native_rms_rsl_tlink_28.28mm_left.txt"
 [2] "/data/scratch/civet-course/complete/output/002_S_1018/thickness/ADNI_002_S_1018_native_rms_rsl_tlink_28.28mm_left.txt"
 [3] "/data/scratch/civet-course/complete/output/005_S_0553/thickness/ADNI_005_S_0553_native_rms_rsl_tlink_28.28mm_left.txt"
 [4] "/data/scratch/civet-course/complete/output/007_S_1222/thickness/ADNI_007_S_1222_native_rms_rsl_tlink_28.28mm_left.txt"
...
...
```

In another window, use `ls` to ensure the file paths you loaded exist
```shell
> ls /data/scratch/civet-course/complete/output/002_S_0559/thickness/ADNI_002_S_0559_native_rms_rsl_tlink_28.28mm_left.txt
/data/scratch/civet-course/complete/output/002_S_0559/thickness/ADNI_002_S_0559_native_rms_rsl_tlink_28.28mm_left.txt
```

Decide on your statistical model and implement.  In this case we are going run a diagnosis contrast while having age and sex in a linear model.  First make sure that your reference group is the normal control group
```R
R> data$DX_bl<-relevel(data$DX_bl, ref="CN")
R> vs <- vertexLm(left_thickness ~ DX_bl + Age + Gender, data)
```

This will fail because we have some failed civet outputs.  We can use the subset command to eliminate the failed files
```R
R> vs <- vertexLm(left_thickness ~ DX_bl + Age + Gender, subset(data, data$CIVETQC==1))
```
Now we need to correct for multiple comparison using FDR
```R
R> vertexFDR(vs)
```

This yields the following output table
```R
FDR Thresholds:
     F-statistic tvalue-(Intercept) tvalue-DX_blAD tvalue-Age tvalue-GenderMale
0.01    4.873942           2.732729       2.827867         NA                NA
0.05    3.011978           2.033562       2.086898   3.806157                NA
0.1     2.325597           2.016547       1.727432   3.297308                NA
0.15    1.935089           2.016547       1.500839   3.028188                NA
0.2     1.665635           2.016547       1.329860   2.828436                NA
```

The first column indicates the level of FDR correction (i.e: 1% FDR, 5% FDR, etc).  Now output the statistics into a text file. First look at the column headers for the stats output 
```R
R> vs
Multidimensional Vertstats file
Columns:       F-statistic R-squared beta-(Intercept) beta-DX_blAD beta-Age beta-GenderMale tvalue-(Intercept) tvalue-DX_blAD tvalue-Age tvalue-GenderMale 
```

You'll notice that the t-values are stored in column #8.  Output that column.
```R
R> write.table(x=vs[,"tvalue-DX_blAD"], col.names=FALSE, row.names=FALSE, file="civet_ADNI_contrast_Feb_2_2016.txt")
```

This simply outputs the statics column that we want to see. Our stats for this comparison are done.
Time to look at the results.  To do this we will need to unload CIVET, and load brain-view2.
```shell
> module unload CIVET/1.1.12
> module load minc-toolkit/1.0.01
> module load brain-view2/1.0^minc-toolkit-1.0.01
```

Use brain-view2, the .obj file you created using the surfaces, and your output statistics table to view your results.
```shell
> brain-view2 lh_average.obj civet_ADNI_contrast_Feb_2_2016.txt 
```

Threshold brain-view2 in order to see the most significant stats that survive FDR at 1% and 5% thresholds as per the thresholds that were output in vertexFDR

# Using CIVET-1.1.12

CIVET-1.1.12 has a known bug where the FWHM of blurring kernels is off by sqrt(2). Thankfully, this can be compensated for by adjusting the command-line parameters so that after the error the values are correct. From a post to minc-users mailing list:
```
Hi,

You have to multiply by sqrt(2) to obtain the correct fwhm in
CIVET-1.1.12 for surface blurring.

-thickness tlink fwhm_desired*sqrt(2)
-area-fwhm fwhm_desired*sqrt(2)
-volume-fwhm fwhm_desired*sqrt(2)

For example, if you want fwhm=20mm, you have to specify
20*sqrt(2)=28.28. However, since fwhm is used in the
filename for the thickness files, I suggest to round
fwhm if you don't want filenames with a dot in them.

If you used a value of 30mm before, then this corresponds
to an effective fwhm of 30/sqrt(2)=21.21mm.

Sorry for the inconvenience.

Claude LePage
```