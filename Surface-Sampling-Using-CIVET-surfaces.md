If you have multi-modal data, this page will take you through some steps on how to use surfaces generated through CIVET on T1 scans (ex: MPRAGE) to sample surfaces of other scans (ex: MP2RAGE, fMRI, etc). Let's use MP2RAGE as an example:

# 1. Align your T1 scan with other scan
The first step is to make sure that your t1 scan and the scan you are interested in sampling from are aligned. To do so, you can use bestlinreg_g. Let's use MP2RAGE as an example for your other scan type. You will use the input file and the input mask from CIVET to perform the alignment. 

` module load minc-tooklit `

` bestlinreg_g -notrans -nmi -source_mask path_to/CIVET/input/subject_mask.mnc -clobber -lsq6 -close path_to/CIVET/subject_t1.mnc path_to/other_scan/MP2RAGE.mnc transform_t1_to_mp2rage.xfm  `


#2. To get the inverse of the linear transform from CIVET
You will need to generate an inverse of the linear transform generated from you CIVET run, using the command xfminvert. You will list the path to the linear transform followed by the name you wish to give the inverted transform you are creating:

` xfminvert path_to/CIVET/output/subject/transforms/linear/subject_t1_tal.xfm subject_invert.xfm`

