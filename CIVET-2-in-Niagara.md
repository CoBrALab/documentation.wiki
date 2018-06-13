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



