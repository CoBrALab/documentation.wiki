## What is BEaST?
[BEaST](http://www.bic.mni.mcgill.ca/ServicesSoftwareAdvancedImageProcessingTools/BEaST) (Brain Extraction based on nonlocal Segmentation Techniqueis) is a software used for brain extraction. It results in the creation of a whole brain mask that once can cull volume from. Brain extraction is an important step in the analysis of brain images. The variability in brain morphology and the difference in intensity characteristics due to imaging sequences make the development of a general purpose brain extraction algorithm challenging. BEaST is robust and was created to produce consistent and accurate brain extraction. This method is based on nonlocal segmentation embedded in a multi-resolution framework. A library of 80 priors is semi-automatically constructed from the NIH-sponsored MRI study of normal brain development, the International Consortium for Brain Mapping, and the Alzheimer’s Disease Neuroimaging Initiative databases.

### Logging in to the compute node

At the CIC, we run BEaST as well as many other softwares (e.g. CIVET) on our compute nodes.  To log in, use the ssh command and identify the number of the machine you wish to access.  There are 10 of these, numbered 01-10.  Pick any machine you like!
```shell
> ssh -Y cicusername@ciccs01 
```
The -Y option allows for graphics usage on the compute node (e.g. viewing a surface).  You will be asked to enter your password to access the compute server.  

### BEaST-pipeline
To run all the steps mentioned above (script 1-4) please use the minc-bpipe-library, using the following commands:

1) get a copy of the pipeline
 ```shell
> git clone https://github.com/CobraLab/minc-bpipe-library.git
```
2) Load the necessary modules
 ```shell
> module load bpipe
> module load minc-toolkit/1.0.04
> module load ANTs/2.1.0
```
3) go to your new created folder
 ```shell
> cd minc-bpipe-library
```
4) put your input files in ``input/``

5) edit your bpipe script so that you run the steps required for BEaST.  To do this, open up the `pipeline.bpipe` using `vi`, `nano` or your favourite editor.  Edit the end of the script to instruct the program to run the beast pipeline on all of your files.

Before:
```shell
Bpipe.run {
 "%.mnc" * [*stuff here*]
}
```
After:
```shell
Bpipe.run {
 "%.mnc" * [n4correct + beast]
}
```
6) start the pipeline
 ```shell
bpipe run -d /path/to/store/outputs /path/to/pipeline.bpipe /path/to/inputs/*mnc
```
You will see a list of the stages to be run being printed in your terminal window.  The pipeline submits the required stages to the cluster, and submits any dependent stages when appropriate.  Leave your terminal window open until you see a message stating that the pipeline is finished.  Run time will vary based on your subject count, but expect BEaST to take at least one day.  More information about the bpipe preprocessing pipeline can be found at https://github.com/CobraLab/minc-bpipe-library. You should be reading the pipeline details to understand how it operates. bpipe assumes MINC2 files for all its operations, if you have MINC2 files, or you don't know, you should be converting your files to MINC2.



#YOU SHOULD NOT BE FOLLOWING THE INSTRUCTIONS BELOW, THIS IS KEPT FOR HISTORICAL REASONS

### Loading modules from the quarantine

BEaST requires certain software packages in order to run.  These packages are loaded into modules.  When you first access the compute node:
```shell
> module list
Currently Loaded Modulefiles:
   1) quarantine
```

This shows that only the quarantine module is loaded, which contains some basic software.  In order to run BEaST, you will need to load some additional modules using the following command:
```shell
> module load minc-toolkit/1.0.01
> module load SGE-extras/1.0
> module list
Currently Loaded Modulefiles:
  1) quarantine         2) minc-toolkit/1.0.01          3) SGE-extras/1.0
```

### Setting up your folders and files

BEaST unlike CIVET has no a required folder structure and naming convention for your input files.  Make a project folder in which you will run BEaST and just put all your t1.mnc data in it.  cd into your project folder. 

### 1. Script:  beast_normalize

The beast_normalize script runs a normalization of the brains first by way of producing transformation files (.xfm files) in order for you to then get the ROIs of the brain volumes. 
This script will create the following files for each subject:
-input.mnc
-output.mnc
-output.xfm


```shell
> beast_normalize input.mnc output.mnc output.xfm -modeldir /opt/quarantine/resources/mni_icbm152_nlin_sym_09c_minc2
```
As you might have several files you want to run BEaSt on, you might want to use this pretty for-loop

```shell
> for file in *; 
> do beast_normalize $file $(basename $file .mnc)_beast.mnc $(basename $file .mnc).xfm -modeldir /opt/quarantine/resources/mni_icbm152_nlin_sym_09c_minc2;
> done
```
As BEaST takes a lot of time, run it with the qbatch. Therefore run the for-loop from above with the option ```shell >job_list ``` to create a job_list that you can than run using qbatch:
```shell
> for file in *; 
> do echo beast_normalize $file $(basename $file .mnc)_beast.mnc $(basename $file .mnc).xfm -modeldir /opt/quarantine/resources/mni_icbm152_nlin_sym_09c_minc2;
> done >job_list
```
and then run

```shell 
> qbatch -N run_beast_normalize job_list 1 6:00:00
```

### 2. Script:  mincbeast

The mincbeast-script creates the actuall masks on the normalized brains. To do this sucessfully, you will need a library of images.  These images can be found at the [minc website] (http://www.bic.mni.mcgill.ca/ServicesSoftwareAdvancedImageProcessingTools/BEaST). As a CIC member you can obtain a find the library in 

```shell 
/opt/quarantine/resources/BEaST_libraries/combined
```

```shell
< mincbeast /opt/quarantine/resources/BEaST_libraries/combined $file $(basename $file .mnc)_mask.mnc -fill -median -conf /opt/quarantine/resources/BEaST_libraries/combined/default.2mm.conf
```
to run it on several files and using qbatch:
```shell
< for file in *_beast.mnc; 
< do echo mincbeast /opt/quarantine/resources/BEaST_libraries/combined $file $(basename $file .mnc)_mask.mnc -fill -median -conf /opt/quarantine/resources/BEaST_libraries/combined/default.2mm.conf;
<done >job_list
```
and then 

```shell
< qbatch -N run_minc_beast job_list 1 6:00:00
```

### 3. Script:  mincresample

The mincresample-script will need to transform the brain mask back that is created in the second step to its original space. mincresample uses the previously made .xfm file to modify the normalized brain mask to place it in the same space as the original native image.

```shell
< mincresample -invert_transformation -like head.mnc -transfomation file.xfm brainmaskfrombeast.mnc brainmasknewthatwillbenative.mnc
```
to run it on several files and using qbatch:

```shell
< for file in *t1.mnc; 
< do echo mincresample -invert_transformation -like $file -transformation $(basename $file .mnc).xfm $(basename $file .mnc)_beast_mask.mnc $(basename $file .mnc)_mask_native.mnc; 
< done >job_list
```

and then 

```shell
< qbatch -N run_mincresample job_list 1 6:00:00
```
### 4. Script: minccalc

The minccalc-script will extract the brain after BEaST is complete. It is taking in the original image and the mask from beast, and outputting only the areas that intersect. Note that the mask should be the native space mask. 

```shell
< minccalc -expression "A[0]*A[1]" orig_mri.mnc mask.mnc output.mnc
```
to run it on several files and using qbatch:
```shell
< for file in *t1.mnc;
< do echo minccalc -expression "A[0]*A[1]" $file $(basename $file .mnc)_mask_native.mnc $(basename $file .mnc)_extract.mnc;
;done >joblist
```
 ```shell
< qbatch -N run_minccalc job_list 1 6:00:00
```

It is also a good idea to view the original image with the mask to see how well the mask was calculated. 
Therefore use:
 ```shell
< Display image.mnc -label mask.mnc 
```


