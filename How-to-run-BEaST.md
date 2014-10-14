## What is BEaST?
[BEaST](http://www.bic.mni.mcgill.ca/ServicesSoftwareAdvancedImageProcessingTools/BEaST) (Brain Extraction based on nonlocal Segmentation Techniqueis) is a software used for brain extraction. It results in the creation of a whole brain mask that once can cull volume from. Brain extraction is an important step in the analysis of brain images. The variability in brain morphology and the difference in intensity characteristics due to imaging sequences make the development of a general purpose brain extraction algorithm challenging. BEaST is robust and was created to produce consistent and accurate brain extraction. This method is based on nonlocal segmentation embedded in a multi-resolution framework. A library of 80 priors is semi-automatically constructed from the NIH-sponsored MRI study of normal brain development, the International Consortium for Brain Mapping, and the Alzheimer’s Disease Neuroimaging Initiative databases.

### Logging in to the compute node

At the CIC, we run BEaST as well as many other softwares (e.g. CIVET) on our compute nodes.  To log in, use the ssh command and identify the number of the machine you wish to access.  There are 10 of these, numbered 01-10.  Pick any machine you like!
```shell
> ssh -Y cicusername@ciccs01 
```
The -Y option allows for graphics usage on the compute node (e.g. viewing a surface).  You will be asked to enter your password to access the compute server.  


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

BEaST unlike CIVET has no a required folder structure and naming convention for your input files.  Make a project folder in which you will run BEaST and just put all your .mnc data in it.  cd into your project folder. 

### 1. Script:  beast_normalize

The beast_normalize script runs a normalization of the brains first by way of producing transformation files (.xfm files) in order for you to then get the ROIs of the brain volumes. 
This script will create the following files for each subject:
-input.mnc
-output.mnc
-output.xfm


```shell
> beast_normalize input.mnc output.mnc output.xfm -modeldir data/chamal/projects
```
As you migh have several files you want to run BEaSt on, you might want to use this pretty for-loop

```shell
> for file in *; 
> do beast_normalize $file $(basename $file .mnc)_beast.mnc $(basename $file .mnc).xfm -modeldir /home/robert/bin/templates/;
> done
```
As BEaST takes a lot of time, run it with the qbatch. Therefore run the for-loop from above with the option ```shell >job_list ``` to create a job_list that you can than run using qbatch:
```shell
> for file in *; 
> do beast_normalize $file $(basename $file .mnc)_beast.mnc $(basename $file .mnc).xfm -modeldir /home/robert/bin/templates/;
> done >job_list
```
and than run
```shell 
> qbatch -N run_beast_normalize job_list 1 6:00:00```

### 2. Script:  mincbeast

The mincbeast-script creates the actuall masks on the normalized brains. To do this sucessfully, you will need a library of images.  These images can be found at the [minc website] (http://www.bic.mni.mcgill.ca/ServicesSoftwareAdvancedImageProcessingTools/BEaST). As a CIC member you can obtain a find the library in ```shell /data/chamal/projects/raihaan/BEaST_libraries/ADNI_library ```.

```shell
< mincbeast /data/chamal/projects/raihaan/BEaST_libraries/ADNI_library $file $(basename $file .mnc)_mask.mnc -fill -median -conf /data/chamal/projects/raihaan/BEaST_libraries/ADNI_library/default.2mm.conf
```
to run it on several files and using qbatch:
```shell
< for file in *_beast.mnc; 
< do mincbeast /data/chamal/projects/raihaan/BEaST_libraries/ADNI_library/ $file $(basename $file .mnc)_mask.mnc -fill -median -conf /home/robert/bin/libraries/matt_ADNI_libary/default.2mm.conf;
<done >job_list

> qbatch -N run_minc_beast job_list 1 6:00:00
```
