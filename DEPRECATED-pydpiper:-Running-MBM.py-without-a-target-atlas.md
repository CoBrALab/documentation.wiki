MICe-build-model is a toolkit that allows you to perform image registration on mouse brains. This works by trying to fit two ore more images into an average. Differences between the average image and individual images allow us to calculate differences between 2 or more groups of mice. For detailed information on how the pipline works at every stage, please consult: <https://wiki.mouseimaging.ca/display/MICePub/MiceBuildModelAlgorithm>. 

In order to run MICe-build-model, you will first create a run directory, ex: mbm_run_date. 

First, you must create a .csv file with a list of absolute paths to all of your input files. The first file in the list will be the target file for your registration, as we will be using a bootstrapping option, so choose wisely. The first row of your .csv file should be "file", following by the list of scan paths. 

Now you can create a config: CIC.cfg file to override the defaults as follows: 
```shell
[CIC]
queue-type=sge
queue-name=all.q
mem=46
memory-factor=1.5
time-to-accept-jobs=180
mem-request-attribute=h_vmem
lsq6-simple=True
lsq6-protocol=/opt/quarantine/pydpiper/2.0.10/pydpiper-lsq12.csv
lsq12-protocol=/opt/quarantine/pydpiper/2.0.10/pydpiper-lsq12.csv
registration-method=ANTS
```

Next, you'll create your run script, which will look something like this: 
```shell
module load minc-toolkit/1.9.15 anaconda/5.0.1-python3 minc-stuffs/0.1.21^minc-toolkit-1.9.15 qbatch pydpiper/2.0.10

export PYDPIPER_CONFIG_FILE=path_to/CIC.cfg

MBM.py --verbose --pipeline-name=whateveryoulike \
--num-executors 26 \
--csv-file path_to/mbm_inputs.csv \
--bootstrap \
--no-nuc \
--lsq6-simple \
--no-run-maget \
--no-common-space-registration \
--maget-no-mask
```

`MBM.py`: the pipeline that will run the registrations. Running `MBM.py --help` in your terminal will give you a list of all the pipeline options. 

`--verbose`: will print jobs to screen

`--pipeline-name`: whatever name makes sense to you

`--num-executors`: number of processing units you will use

`--csv-file`: your input csv-file. You can also just use --files and point to a folder with your input files. 

`--bootstrap`: uses the first scan as the target scan (instead of the atlas) for the registrations

`--no-nuc`: turns off non-uniformity correction

`--lsq6-simple`: this is useful if your scans are well aligned (it will cut down on computational time). The default is `--lsq6-large-rotations`, which you may want to use if your scans are not aligned (more that 15 degrees offcenter)

`--no-run-maget`: turns off the MAGeT run.

`--no-common-space-registration`: self-explanatory. 

Once your pipeline has run to completion, you are ready to quality control your outputs. In your run directory, look for the `pipeline_name_processed` directory, in which there will be a folder for each subject, within which there is a `tmp` folder. In the `tmp` folder, you will have a image you can use to check if your registrations were successful, ending in `lsq6_QC_image.png`. Check this for each subject. 


Assuming your scans have passed quality control, you are ready to look for results. Within your run folder you will have a determinants.csv, in which the absolute paths to your absolute and relative jacobians lives. You'll have columns with paths to both the Absolute Jacobians (log_full_det) and the Relative Jacobinas (log_nlin_det).

The next thing to look at is blurring factor, which shows up near the end of the file (0,0.2). This allows some amount of deformation "bleeding" from one voxel to the nearby voxels. Some amount of influence on neighbouring voxels is necessary. It's unlikely that only a single voxel would grow or shrink in isolation, it must "tug" on surrounding tissue. It smooths out the deformation field which you can imagine as a 3D grid embedded in your scans. Generally, 0.2 is what you want to use.

In the terminal, navigate to the folder you made in step 1 for the statistical analysis. Load up the following modules in this order:

Start rstudio
```R
module load R/3.4.0
module load rstudio
module load R-extras/3.4.0
module load minc-toolkit/1.9.16
module load RMINC/1.5.1.0^minc-toolkit-1.9.16^R-3.4.0
module load rstudio
```
Set the working directory for rstudio to the folder that you made for this analysis.

Write and run a script to model your Jacobians.

The mincLm() function is a good starting place. This will perform a linear model at every voxel. You can use a brain mask to limit statistical comparisons to the brain, and use the False Discovery Rate correction to perform a multiple comparisons correction. 

Visualization steps in Display are explained in: "Introduction to Two Level Model Building with Pydpiper"