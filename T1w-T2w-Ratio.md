# **1) How to create T1w/T2w image**

## Steps:
1. Register T2w to T1 using rigid body transformation

     ``bestlinreg_g -nmi -lsq6 T2.mnc T1.mnc transform.xfm``

     ``mincresample -like T1.mnc -sinc -short -unsigned -transform transform.xfm T2.mnc T2_lsq6.mnc``

2. Create T1w/T2w images

     `minccalc -expression "(A[0]>0.05*$(mincstats -quiet -max T1.mnc) && A[1]>0.05*$(mincstats -quiet -max T2_lsq6.mnc))?A[0]/A[1]:0" T1.mnc T2_lsq6.mnc ratio.mnc`

# **2) Extracting the T1w/T2w values for Subcortical structures**

## Steps:
### 1) Filtering T1w/T2w values

> From Glasser & Van Essen, 2011: **Method for correcting aberrant T1w/T2w values**
> _“Each vertex’s cortical thickness and T1w/T2w values were compared with the mean values of the neighbors within 10 steps across the surface. If the values of both the cortical thickness and the T1w/T2w exceeded 2 SDs from the mean, it was assumed that an error had occurred in surface reconstruction and thus the data were unreliable. These values were replaced by a Gaussian-weighted average of their neighbors using a geodesic distance weighting. Only vertices having cortical thickness values and T1w/T2w values <2 SDs from the mean were included in the Gaussian weighted average.”_

#### Steps (developed by Rai; see /data/chamal/projects/raihaan/projects/misc/t1t2-ratio/filter_instructions for detailed instructions):
1. Create a subject folder for each subject
2. Transfer the T1w/T2w ratio images into its corresponding subject folder
3. Transfer the maget labels into its corresponding subject folder
4. Convert all mnc files to nii file format using mnc2nii command

     Note: before converting the label mnc file into a nii file, need to normalize the label range, to ensure that label 1 doesn't end up as 1.01 in conversion

     `mincreshape -normalize -unsigned -byte -image_range 0 255 -valid_range 0 255 labels.mnc labels_fix.mnc `

5. Create a lookup .csv table with label number and structure name; see example: /data/chamal/projects/raihaan/projects/misc/t1t2-ratio/label_lookup.csv. The column names must be the same as those used in this example .csv
6. Make a copy of Rai’s filtering script in your working directory

     `cp /data/chamal/projects/raihaan/projects/misc/t1t2-ratio/generic_t1t2_filter.py .`
7. Run script generic_t1t2_filter.py on each subject

     `module unload minc-toolkit`

     `module load anaconda qbatch`

     `for subj in *HA*; do echo python generic_t1t2_filter.py --resn 0.64 --lookup labels_subcort.csv --subjdir $subj --t1t2_stem ratio.nii.gz --label_stem labels.nii.gz --left_gp_lb 2 --right_gp_lb 5; done > filterjobs`


          It assumes the files in a given folder pertain to 1 subject. Required inputs:

          --resn resolution of T1w/T2w files
     
          --lookup .csv lookup table with label,structure name 

          --subjdir path to directory containing subjects files. this folder should contain 2 files: nifti t1t2 image and a nifti label for the given subject

          --t1t2_stem suffix of T1w/T2w image - so it knows which file in subjdir is the T1w/T2w image

          --label_stem suffix of label file - so it knows which file in subjdir is the label_file
          
          Optional Inputs:
          --left_gp_lb the label value for the left gp, if included in label set
          --right_gp_lb the label value for the right gp, if included in label set

As noted in the optional inputs, if your label set includes the globus pallidus you must include the appropriate option to specify the label values for the left and right gp.  As the gp is a smaller structure, a slight modification to the smoothing parameters is required.  If your label set does not include these structures, do not use the --left_gp_lb or --right_gp_lb options.



8. Submit jobs

     `qbatch -c 1 --ppj 2 -w 1:00:00 filterjobs`

     Please note: these settings that have worked when running about 100 Healthy Aging Subjects
9. Get summary stats for all subjects

     The generic_t1t2_filter.py script outputs two .csv files for each subject - one containing the mean t1/t2 
     in each structure and another containing the stdev of t1/t2 in each structure.  Use bash to concatenate 
     these for all subjects.

     `head -n1 subject1/subject1_meant1t2.csv > group_meant1t2.csv #Get the header
      for subj in allsubjectdirs; do tail -n1 $subj/"$subj"_meant1t2.csv; done >> group_meant1t2.csv`

### **3) Compute average T1w/T2w value for structure of interest**
	
Create a new ratio images that contains only the T1w/T2w values (after filtering) for the structure(s) of interest 

#### Steps: 
Need to have the following module loaded: `module load FSL`
1. Invert labels -- will get label 0 only for the striatum (for example)

     `fslmaths labels.ni.igz  -binv inverted-labels.nii.gz`

2. Create ratio image with corrected t1w/t2w values in region of interest

     `fslmaths ratio.nii.gz -mul inverted-labels.nii.gz -add L_stri_filter.nii.gz ratio-filter.nii.gz`

     Note: L_stri_filter.nii.gz  is the output of the generic_subcorticalfilter.py script (see above)

3. Create mnc version of filtered ratio image using the nii2mnc command
4. Compute average T1w/T2w value

     `mincstats -mask labels.mnc -mask_binvalue 1 ratio-filter.nii.gz -mean`

     You can also obtain the stdev of the T1w/T2w values and number of voxel for your region of interest using this command (by changing the -mean to -stddev or -count, respectively) - this values are useful for plotting T1w/T2w with a visual representation of the variance (as is detailed in the section below)

You can reference the script /data/chamal/projects/stephanie/HA_subcortical/filtered-t1t2/get-t1t2-values.sh for more information.

# **4) How to plot average T1w/T2w across age, where the size of the point denotes the variance (developed by Gabe), in R**

```R
library(metafor)
library(ggplot2)

subjects_incl_stddev <- read.csv("/data/chamal/projects/stephanie/HA_subcortical/myelination/subjects_incl_stddev.csv")
subjects_incl_stddev$L_str_var = subjects_incl_stddev[,"L_str_stdev"]^2
subjects_incl_stddev$age2 = subjects_incl_stddev[,"age"]^2

model = rma(L_str_mean, vi = L_str_var, mods = ~ age + age2, data = subjects_incl_stddev, method ="FE")
predframe  = as.data.frame(predict(model))
ggplot(data=subjects_incl_stddev,aes(x=age,y=L_str_mean,size=1/L_str_var))+
  geom_point(data=subjects_incl_stddev,shape=16)+
  geom_line(data=subjects_incl_stddev,aes(x=age,y=predframe$pred,size=1))+
  geom_ribbon(data=predframe,aes(x=subjects_incl_stddev$age, ymin=pred+se,ymax=pred-se),alpha=0.3, inherit.aes = FALSE)

```

Example of plot:


![](http://i63.tinypic.com/ng1sua.png)





