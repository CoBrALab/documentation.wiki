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
