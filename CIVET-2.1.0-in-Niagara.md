[CIVET](http://www.bic.mni.mcgill.ca/ServicesSoftware/CIVET) is software for computing cortical surfaces and thickness maps from T1w images. 

For the tutorial go to: [Tutorial](http://www.bic.mni.mcgill.ca/ServicesSoftware/CIVET-2-1-0-Basic-Usage-of-CIVET).

## Logging in to a workstation

```
ssh username@niagara.computecanada.ca

```
## Load the modules

```
module load gcc/7.3.0 boost/1.66.0 hdf5/1.8.20 gnu-parallel CIVET/2.1.0 qbatch/git
```

## Setting up your folders and files

CIVET has a required folder structure and naming convention for your input files.  Make a folder in which you will run CIVET.  cd into your project folder and make input and output folders.

```
mkdir mycivet
cd mycivet
mkdir input

```

Your input folder is where you will place all your images.  Populate your input folder with the images you wish to process. 

CIVET requires the image files to follow a strict naming convention. The native MRI files must have the following filename structure:

```
$source_t1 = <prefix>_<id>_t1.mnc
$source_t2 = <prefix>_<id>_t2.mnc
$source_pd = <prefix>_<id>_pd.mnc
$source_mask = <prefix>_<id>_mask.mnc
```
For example, my prefix is `ed`, so my files will be `ed_sub-001_t1.mnc, ed_sub-002_t1.mnc`. 

If you ran the in-house [Minc Bpipe pipeline](https://github.com/CobraLab/minc-bpipe-library), your T1w images are the ones named `*.cutneckapplyautocrop.mnc` as CIVET prefers images with skull. 

You can also add the brain mask if you already have it (not a necessity). In `bpipe-outputs`, they are named `*.cutneckapplyautocrop.beastmask.mnc`. Place them in the same input folder. 

In the end you must have your `input/` folder populated with something like this: `ed_sub-001_t1.mnc, ed_sub-001_mask.mnc, etc.` 

### Some important notes:

* MAKE SURE YOU ARE RUNNING NATIVE SPACE IMAGES AND NOT THE NORMALISED ONES (or Mallar's wrath will descend upon you and your generation).
* Do not use long names, try shortening them.
* If you have to mass rename files, learn loops in bash, such as `for file in *.cutneckapplyautocrop.mnc; do mv ${file} ed_${file%%.*}_t1.mnc; done`.

## Prepare the settings and the job list file for processing

First, choose the configuration you want for your subjects, you can find it [here](http://www.bic.mni.mcgill.ca/ServicesSoftware/CIVET-2-1-0-Basic-Usage-of-CIVET). Once you have it, you can run it on the command line, though it would be very long to run each subject by hand, it can be done.

You just need to run this line for example: 

`CIVET_Processing_Pipeline -sourcedir $MYPWD/mycivet/input -targetdir
$MYPWD/mycivet/output -prefix ed -no-granular -spawn -model
icbm152nl_09s -N3-distance 0 -interp sinc -lsq12 -resample-surfaces -thickness tlink 20 -no-combine-surfaces
-area-fwhm 40 -volume-fwhm 40 -mean-curvature -surface-atlas AAL -no-animal -VBM -run sub-101_t1`

However, this is a waste of time and you really want to use the processing nodes.

To send just one subject, simply make a text file or a job file or list.

`echo CIVET_Processing_Pipeline -sourcedir $MYPWD/mycivet/input -targetdir
$MYPWD/mycivet/output -prefix ed -no-granular -spawn -model
icbm152nl_09s -N3-distance 0 -interp sinc -lsq12 -resample-surfaces -thickness tlink 20 -no-combine-surfaces
-area-fwhm 40 -volume-fwhm 40 -mean-curvature -surface-atlas AAL -no-animal -VBM -run sub-101_t1 > job_list`

Then `qbatch -N mycivet --chunksize 40 -j 40 --walltime=24:00:00 job_list`

Niagara nodes have 40 cores, and so you can run 40 processes in each job by setting chunksize to 40.  Setting -j to 40 allows all 40 processes to run in parallel. 
If you want to make a job file of all your subjects, then you can use this script, just save it as `civet_run`or whatever name you want using i.e. `nano civet_run`, and copy the contents:

```
CIVET_FOLDER=$PWD
PREFIX=ed                       #MODIFY: your input file name prefix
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
-N3-distance 0 \
-interp sinc \
-lsq12 \
-resample-surfaces \
-thickness tlink 20 \
-no-combine-surfaces \
-area-fwhm 40 \
-volume-fwhm 40 \
-mean-curvature \
-surface-atlas AAL \
-no-animal \
-VBM \
-run \
$@ \
${id}
EOF
echo $id >> ids
done > job_list
echo
echo "File job_list contains CIVET jobs. Run the following command to run it:"
echo "qbatch -N civet --chunksize 8 --walltime=24:00:00 job_list"
echo
```
Then run in your `mycivet` folder `./civet_run`

This should create an `ids` and a `job_list` file.
The `ids` file contains the id of each subject per line.
The `job_list` file contains a line of commands per subject. 
Make sure to check them before running.

After that just run:
`qbatch -N civet --chunksize 8 --walltime=24:00:00 job_list`

Check your progress using:
`squeue -u username`
### Notes on this section: 

* You can use the civet_run options as default, but I suggest you dig well on the details that may improve your particular study.
* Remember to modify the prefix in the civet_run file.
* 24 hours is the minimum time to run it in Niagara.

## Notes:

The AAL atlas does not include areas 61 and 62 now (IPL.L and IPL.R), even though the README says it does.


