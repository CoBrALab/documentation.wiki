## Run CIVET with the option -VBM

In the `output` folder you will get a `VBM` folder which will have 3 minc files with 3 different tissues: CSF, GM, WM.

To analyze the VBM data, create the main dataset in R. From that dataset, add the MINC files for each subject:

Example

For gray matter

```
morpho_dataset_3$vbm_gm <- paste("/media/egarza/INP_MRI_Backup/projects/INP/conectome_inp/analysis/civet_JUL2017/output/",morpho_dataset_3$group,"_",morpho_dataset_3$mri_id,"/VBM/coca_",morpho_dataset_3$group,"_",morpho_dataset_3$mri_id,"_smooth_8mm_gm.mnc",sep="")
```

For white matter

```
morpho_dataset_3$vbm_wm <- paste("/media/egarza/INP_MRI_Backup/projects/INP/conectome_inp/analysis/civet_JUL2017/output/",morpho_dataset_3$group,"_",morpho_dataset_3$mri_id,"/VBM/coca_",morpho_dataset_3$group,"_",morpho_dataset_3$mri_id,"_smooth_8mm_wm.mnc",sep="")
```

You should now have a variable with the gray matter VBM and the white matter VBM for each subject. Make sure the files exist.

If you look at the VBM for each subject, you will notice they include the skull. We will need to focus the analysis with a mask. If you know which model CIVET used for the Normalisation, then you can use that and its brain mask.

For people in Scinet, here are the ones I used:

```
/project/m/mchakrav/quarantine/CIVET/1.1.12/build/Linux-x86_64/share/mni-models/mni_icbm152_t1_tal_nlin_sym_09a.mnc
/project/m/mchakrav/quarantine/CIVET/1.1.12/build/Linux-x86_64/share/mni-models/mni_icbm152_t1_tal_nlin_sym_09a_mask.mnc
```
 
Mask has to be the same dimension, so we need to resample if they are not the same.


```
mincresample mni_icbm152_t1_tal_nlin_sym_09a_mask.mnc -like ../output/HC_001/VBM/coca_HC_001_smooth_8mm_gm.mnc mni_icbm152_t1_tal_nlin_sym_09a_mask2.mnc
```
