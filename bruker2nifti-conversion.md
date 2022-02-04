# For anatomical data only:
Install bruker2nifti on conda environment from https://github.com/SebastianoF/bruker2nifti:

1. create a new conda environment: conda create -n bruker2nifti_1.0.4 python=3.7
2. activate environment: source activate bruker2nifti_1.0.4
3. install dependencies: conda install setuptools numpy nibabel
4. install bruker2nifti: pip install bruker2nifti==1.0.4

Recommended bruker2nifti execution: 

```bash
bruker2nifti -i raw_data/20190807_MCH_MFC_054.UE1 -o raw_nii -qform_code 1 -sform_code 1 -correct_slope -correct_offset -verbose 1
```

Further corrections on the bruker2nifti outputs are recommended, as the left-right orientation is inverted in the anatomical image, and the XYZ axis of the images may not be consistently representing the same anatomical axes. You can run the following script to re-orient the anatomical image and convert the axes to a consistent RAS orientation, where X=right-left, Y=Anterior-Posterior and Z=Superior-Inferior axes:

```bash
python /data/chamal/projects/Gabriel_DG/utils_scripts/process_bru2nii_outputs.py functional_image.nii.gz anatomical_image.nii.gz output_folder
```

# For fMRI data: <br/>
For those of you converting fMRI data (EPIs and anatomical scans), this is the method! For structural, still use the above. 
Updated 20220204

Best practice as of now is using brkraw. https://brkraw.github.io/ 

### Installation
Directions for installation here: https://brkraw.github.io/docs/gs_inst.html

Here are some instructions for working with python environments: https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-with-commands

For example, create an environment named brkraw with python installed:<br/>
```conda create -n brkraw python=3.7.9```

Activate your environments:<br/>
```conda activate brkraw```

Install brkraw:<br/>
```pip install git+https://github.com/brkraw/bruker```

### Access file information

Then you can read information about your files as follows:<br/>

```brkraw info 20201202_MCH_NEO_DEV_003.5q1/```

### Convert from bruker to nifti

You can convert all scans in one folder as follows:<br/>

```brkraw tonii 20201202_MCH_NEO_DEV_003.5q1/```

If you know your FLASH is the 4th scan, for example, and only want to convert that, you can do as follows:<br/>

```brkraw tonii 20201202_MCH_NEO_DEV_003.5q1/ -s 4```

### Convert from bruker to nifti (BIDS format)


Brkraw can help you automatically format all your niftis into the standardized BIDS format. This is convenient for running RABIES, as RABIES requires your data to be in BIDS. Otherwise, it is also good practice to use BIDS.

First generate a BIDS datasheet (.xlsx):<br/>

```brkraw bids_helper <input directory with your bruker files> <name of xlsx file>```

In that file you will find a column for the filename of each scan (RawData), the id for each subject (SubjID), the session or timepoint for that scan (SessID), and the scan number (ScanID) and its type of scan (DataType). An example of this is shown in the next figure: 

<img width="973" alt="Screen Shot 2021-10-03 at 6 14 00 PM" src="https://user-images.githubusercontent.com/65029012/135773364-3a95ce61-bb38-4685-8bfb-a8788f0abc6b.png">

Now you can convert your scans using:<br/>

```brkraw bids_convert <path to bruker scans> <path to xlsx file> -o <path to directory for converted scans>```


