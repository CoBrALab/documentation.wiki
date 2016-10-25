If you have multi-modal data, this page will take you through some steps on how to use surfaces generated through CIVET on T1 scans (ex: MPRAGE) to sample surfaces of other scans (ex: MP2RAGE, fMRI, etc). Let's use MP2RAGE as an example:

# 1. Align your T1 scan with other scan
The first step is to make sure that your t1 scan and the scan you are interested in sampling from are aligned. To do so, you can use bestlinreg_g. You will use the input file and the input mask from CIVET to perform the alignment. 

` module load minc-tooklit `

` bestlinreg_g -notrans -nmi -source_mask path_to/CIVET/input/subject_mask.mnc -clobber -lsq6 -close path_to/CIVET/subject_t1.mnc path_to/other_scan/MP2RAGE.mnc transform_t1_to_otherscan.xfm  `


# 2. To get the inverse of the linear transform from CIVET
You will need to generate an inverse of the linear transform generated from you CIVET run, using the command xfminvert. You will list the path to the linear transform followed by the name you wish to give the inverted transform you are creating:

` xfminvert path_to/CIVET/output/subject/transforms/linear/subject_t1_tal.xfm subject_t1_tal_invert.xfm`

# 3. To get the transform from the cosine direction correction:
CIVET will set all cosine direction angles to be 90 degrees, so we want the inverse of this transform as well. You will use the command dircos_to_xfm, list the path to the t1 image you used as inputs for your CIVET run, followed by the name for the transform you are creating:

` dircos_to_xfm path_to/CIVET/input/subject_t1.mnc subject_dircos.xfm; done

# 4. Combine the two transforms you just created
Now you will combine the two transforms you just created into one using the command xfmconcat:

` xfmconcat subject_t1_tal_invert.xfm subject_dircos.xfm subject_cobmined.xfm`

# 5. To transform the CIVET mid-surface into an object
Now you will use the transform you just created to convert both the left and right CIVET mid surface into an object. Once you've done this, you can use Display to see if your new objects align well with your "other scan". 

` transform_objects path_to/CIVET/output/subject/surfaces/subject_mid_surface_left_81920.obj subject_combined.xfm subject_transformed_left.obj `

` transform_objects path_to/CIVET/output/subject/surfaces/subject_mid_surface_right_81920.obj subject_combined.xfm subject_transformed_right.obj `

# 6. Sampling the surface of your other scan
Now that you've checked that your objects are well aligned, you will use the volume_object_evaluate command to apply your newly created objects to the "other scan":

` volume_object_evaluate path_to/otherscan.mnc subject_transformed_left.obj subject_sampled_surface_left.txt ` 
` volume_object_evaluate path_to/otherscan.mnc subject_transformed_right.obj subject_sampled_surface_right.txt `

# 7. Smooth your text files
If you are interested in performing statistics on your sampled surfaces, it is can help to smooth them. We will be using a CIVET tool to do the smoothing so you will need to open a new terminal window and load the appropriate modules: 
` module load anaconda/2.3 `
` module load CIVET/1.1.12 `
` module load CIVET-extras/1.0 `
` depth_potential -smooth 28.28 subject_sampled_surface_left.txt subject_transformed_left.obj subject_sampled_surface_left_smooth.txt `

# 8. Resample the smoothed text files into RSL space
This will give you homology with the CIVET vertices between your subjects. 

`surface-resample /opt/quarantine/CIVET/1.1.12/build/CIVET-1.1.12/models/surf_reg_model_left.obj path_to/CIVET/output/subject/surfaces/subject_mid_surface_left_81920.obj subject_sampled_surface_left_smooth.txt path_to/CIVET/output/subject/transforms/surfreg/subject_right_surfmap.sm subject_surface_left_rsl.txt `

