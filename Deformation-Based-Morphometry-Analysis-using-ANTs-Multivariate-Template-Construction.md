# Cross-sectional analysis
1. have all your converted input-files (.nii format) in an input folder   
2. run ANTs Multivariate Template Construction as instructed (https://github.com/CobraLab/documentation/wiki/ANTs-Multivariate-Template-Construction)
3. now you can create your JacobianDeterminants - make a folder e.g. called "JacDeterminant"
 similar to mbm you can create a relative Jacobian only looking at the non-linear part of the registration:

>for file in *InverseWarp.nii.gz; do CreateJacobianDeterminantImage 3 $file JacDeterminant/$('creative name matching for new name using basename for example')_relJAc.nii.gz 1; done

you can also create an absolute Jacobian -combining the linear and non-linear transformations- by first creating the composite distortion field (mkdir CompDistField). These combine the 'GenericAffine' linear transformation associated with each file (inversed) with the 'InverseWarp' non-linear transformation to capture the entire transformation necessary to go from the average template back to the original file but in the space of the final template: 
again I will leave the creative name matching up to you...

An example:
>antsApplyTransforms -d 3 -r FLAtemplate0.nii.gz -t [FLAPARKs27_t1new_extractedtemplate0170GenericAffine.mat,1] -t FLAPARKs27_t1new_extractedtemplate0171InverseWarp.nii.gz -o [CompDistField/s27_t1new_extracted_cdf.nii.gz,1] --verbose

The for loop to do it:
>for file in ../input/*.nii.gz; do antsApplyTransforms -d 3 -r FLAtemplate0.nii.gz -t [$(ls FLAPARK$(basename $file 0.nii.gz)*GenericAffine.mat),1] -t FLAPARK$(basename $file 0.nii.gz)*InverseWarp.nii.gz -o [CompDistField/$(basename $file template0.nii.gz)_cdf.nii.gz,1] --verbose; done

Now you create the Jacobian Determinants out of these composite distortion field files like above.

>for file in *_cdf.nii.gz; do CreateJacobianDeterminantImage 3 $file ../JacDeterminant/$('creative name matching for new name using basename for example')_absJAc.nii.gz 1; done

4. The Jacobian determinant files then need to be converted to minc and blurred:

>for file in *.nii.gz; do nii2mnc $file $(basename $file .nii.gz).mnc; done

>for file in *.mnc; do echo mincblur -fwhm 2 $file $(basename $file .mnc)_fwhm2mm; done > joblist
>qbatch joblist

The files can now be analysed in R using RMINC. One might want to bpipe the group-average to obtain a mask for the analysis.

# Longitudinal repeated measures analysis
soon to come