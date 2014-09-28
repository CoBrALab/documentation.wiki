A HOW TO GUIDE: VERTEX WISE ANALYSIS



This analysis is not only for cortical thickness but also for subcortical shape. VWA can also be used for surface area.  For the subcortical shape type analyses you would just need to use subcortical text files for shape and surface area.

HOW TO RUN IT:

First we will need to create an average surface from data that has been processed through CIVET.  You need an average surface of each hemisphere that is representative of your population to plot on where the diffences in cortical thickness are. 

To do this, change the directory to the place where want to store analysis.  Use the command average_surfaces to create an average surface. Make a surface for left and right surfaces seperately:

@ average_surfaces  average_lh.obj none none 0 /projects/jp/civet/output/*/surfaces/nov23_*_gray_surface_rsl_left_81920.obj

@ average_surfaces  average_rh.obj none none 0 /projects/jp/civet/output/*/surfaces/nov23_*_gray_surface_rsl_right_81920.obj
______________________________________________________________________________________________
EXAMPLE:

For the left in this scenario:

@ average_surfaces average_lh.obj none none 0 /projects/robert/current/depression/CIVET/CIVET_out_1.1.10/*/surfaces/*_gray_surface_rsl_left_81920.obj

It should then start listing the outputs of all the files its going into:

1:  /projects/robert/current/depression/CIVET/CIVET_out_1.1.10/0101/surfaces/DEP_0101_gray_surface_rsl_left_81920.obj
2:  /projects/robert/current/depression/CIVET/CIVET_out_1.1.10/0102/surfaces/DEP_0102_gray_surface_rsl_left_81920.obj
3:  /projects/robert/current/depression/CIVET/CIVET_out_1.1.10/0103/surfaces/DEP_0103_gray_surface_rsl_left_81920.obj
4:  /projects/robert/current/depression/CIVET/CIVET_out_1.1.10/0104/surfaces/DEP_0104_gray_surface_rsl_left_81920.obj
5:  /projects/robert/current/depression/CIVET/CIVET_out_1.1.10/0105/surfaces/DEP_0105_gray_surface_rsl_left_81920.obj
6:  /projects/robert/current/depression/CIVET/CIVET_out_1.1.10/0106/surfaces/DEP_0106_gray_surface_rsl_left_81920.obj
7:  /projects/robert/current/depression/CIVET/CIVET_out_1.1.10/0107/surfaces/DEP_0107_gray_surface_rsl_left_81920.obj
______________________________________________________________________________________________

Check to see if the two surfaces you made are there:
@ ls [you should see them printed out]

Next, you need to check the surfaces in brain-view2 to be certain they look accurate. To do this simply type:

@ brain-view2 average_lh.obj average_rh.obj

You can also bring them up individually:

@ brain-view2 average_lh.obj
OR
@ brain-view2 average_rh.obj

Now that you are completed this you are ready to do the vertex wise analysis.  This will be done in "R".  To start R simply type:

@ R

NOTE: Make sure you load the correct version of R, just in case

@ module list
-returns the listed modules you have active

@ module load R/2.15.0
- ensures you load R package 2.15.0

Now that you have R up and running you need to load the RMINC library.  This package will help with this analysis.  Simply type in:

library(RMINC)
______________________________________________________________________________________________
EXAMPLE:

A sucesssful result in loading this package should look like this:

> library(RMINC)
Loading required package: grid
Loading required package: lattice
Loading library: RMINC  (Package: RMINC, Library path: /quarantine/R/2.15.0/lib64/R/library)

> 
______________________________________________________________________________________________

Now that you have the required package ready, you can read in your datafile.  You need to make sure that your data file has:
1 - the civet id's (this means just the IDs themselves, like the one in the datafile.txt, not what you called the image.  For example for subject MRI scan DEP_0931_t1.mnc make sure under your CIVET_ID collumn you have 0931 not DEP_0931_t1).  However, filenames staring with 0 as in 0931 will cause probelms in R and it is best to avoid this!
2 - and also the independent values (independednt values are things like level of some biomarker etc.)
3 - and the covariates (these may include things like sex, age, etc.)

Now read in your data folder:

@ gf <- read.csv('YOURDATAFOLDER.csv', sep=";")

In our above EXAMPLE it would look like this:

@ gf <-read.csv('deponlymaster.csv', sep=",")

You access each column using the "$" sign.  
______________________________________________________________________________________________
For EXAMPLE:

We can print out all the age variables:

@ gf$Age

this should output somthing similar to:

> gf$Age
 [1] 45 27 23 32 46 23 32 21 21 41 28 40 29 45 26 36 37 39 28 32 34 36 41 42 37
[26] 24 20 36 39 22 26 28 23 27 33 25 29 47 30 36 19 21 47 39 25 27 27 50 37 24
[51] 38 44 32 22 43 39 46 36 34 22 24 25 31 38 28 28 26 33 35 27 27 27 48 23 36
[76] 20 40 43 36 27 32 27 35 30 42
> 
______________________________________________________________________________________________

Now print out a summary of these variables. Type:

@ summary(gf$Age)

______________________________________________________________________________________________
For EXAMPLE:

> summary(gf$Age)
   Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
  19.00   26.00   32.00   32.31   38.00   50.00 
______________________________________________________________________________________________

To print out a Summary on entire dataset:

@ summary(gf)

Now we will need to create a data table for the vertex-wise analysis.  To do this we need to merge the thickness outputs for each subject to their given data cells. 

@ gf$left_thickness <- paste("/projects/jp/civet/output/",gf$CIVET_ID,"/thickness/nov23_", gf$CIVET_ID, "_native_rms_rsl_tlink_20mm_left.txt", sep="")

So for our above example case we did:

@ gf$left_thickness <- paste("/projects/robert/current/depression/CIVET/CIVET_out_1.1.10/",gf$CIVET_ID,"/thickness/DEP_", gf$CIVET_ID, "_native_rms_rsl_tlink_20mm_left.txt", sep="")

This esentially creates another collumn in your orignal datasheet that you loaded in called "left_thickness".  NOTE that this doesnt attach permanently onto your original dataframe that you loaded in.  If you close R and do not save, the collumn will not be present in the original file.  You must save the file if you want it to be available to you after.  This will be demonstrated below.

First, you should check to make sure that your new dataframe looks the way its supposed to with the links to the thickness in the correct rows.  To do this, export your new dataframe and call it something else.  Open it up with libre office.

@ write.csv(file='check', gf)

This will create a file "check" from your newly pasted dataframe named "gf" so that you can check over.  This new "check.csv" will pe placed in your analyses folder (i.e. the folder you started R in).  Go to this folder through your computer file system and open up your check.csv file with LibreOffice or excel and see if the collumn is there.  You can also print the filenames to the terminal to see if the filenames actually exist:

@ gf$left_thickness

______________________________________________________________________________________________
For EXAMPLE:

If:

@ gf$left_thickness

The output of the above should look something like this:

1:  /projects/robert/current/depression/CIVET/CIVET_out_1.1.10/0101/surfaces/DEP_0101_gray_surface_rsl_left_81920.obj
2:  /projects/robert/current/depression/CIVET/CIVET_out_1.1.10/0102/surfaces/DEP_0102_gray_surface_rsl_left_81920.obj
3:  /projects/robert/current/depression/CIVET/CIVET_out_1.1.10/0103/surfaces/DEP_0103_gray_surface_rsl_left_81920.obj
4:  /projects/robert/current/depression/CIVET/CIVET_out_1.1.10/0104/surfaces/DEP_0104_gray_surface_rsl_left_81920.obj
5:  /projects/robert/current/depression/CIVET/CIVET_out_1.1.10/0105/surfaces/DEP_0105_gray_surface_rsl_left_81920.obj
6:  /projects/robert/current/depression/CIVET/CIVET_out_1.1.10/0106/surfaces/DEP_0106_gray_surface_rsl_left_81920.obj
______________________________________________________________________________________________

Make sure that the pathways are pointing to the correct files by checking a couple.  Open up a "finder" or GUI "folder" window.  Follow the pathway given to see if you get to the correct file.  If the path is not correct you will encounter probelms!

After generating the thickenss collumn for the left, we are now ready for vertex-wise stats! To begin we need to create a new vertex linear model.

@ vs <- vertexLm(left_thickness ~ Age + Gender + Group, gf)

The above code basically creates a vertex wise linear model that is saying "look at if "left_thickness" is changing based on the "Group" status if you covary for "Age" and "Gender".

Now write the table out into a file:

@ write.table(file="left_thickness_groupdiff.txt", vs, col.names=FALSE, row.names=FALSE)

Now for correct for multiple comparisons (FDR Correction) by doing the following:

@ vs[is.nan(vs)]<-0
@ vertexFDR(vs)
______________________________________________________________________________________________
WHAT IS FDR?!

False discovery rate (FDR) control is a statistical method used in multiple hypothesis testing to correct for multiple comparisons. In a list of findings (i.e. studies where the null-hypotheses are rejected), FDR procedures are designed to control the expected proportion of incorrectly rejected null hypotheses ("false discoveries"). FDR controlling procedures exert a more stringent control over false discovery but they are less stringent compared to familywise error rate (FWER) procedures (such as the Bonferroni correction), which seek to reduce the probability of even ONE false discovery, as opposed to the expected proportion of false discoveries. Thus FDR procedures have greater power at the cost of increased rates of type I errors, i.e., rejecting the null hypothesis of no effect when it should be accepted.
______________________________________________________________________________________________

This should print out a table that looks like the following:

THIS TABLE WILL BE VISIBLE IN TERMINAL:

Computing FDR threshold for all columns
  Computing threshold for  F-statistic 
  Computing threshold for  (Intercept) 
  Computing threshold for  Age 
  Computing threshold for  Gender 
  Computing threshold for  GroupHealthy 
Multidimensional MINC volume
Columns:       F-statistic (Intercept) Age Gender GroupHealthy 
[1] "/projects/robert/current/depression/CIVET/CIVET_out_1.1.10/DEP_0901/thickness/DEP_0901_native_rms_rsl_tlink_20mm_left.txt"
Degrees of Freedom: c(3, 81) 81 81 81 81 
FDR Thresholds:
     F-statistic (Intercept)      Age   Gender GroupHealthy
0.01          NA    12.00061       NA 4.824608           NA
0.05          NA    12.00061       NA 3.861062           NA
0.1     8.671976    12.00061 3.639332 3.602677           NA
0.15    7.857915    12.00061 3.260253 3.406666           NA
0.2     7.218963    12.00061 3.014994 3.184010           NA
Warning messages:
1: In qobj$pvalue <- pvals : Coercing LHS to a list
2: In qobj$pvalue <- pvals : Coercing LHS to a list
3: In qobj$pvalue <- pvals : Coercing LHS to a list
4: In qobj$pvalue <- pvals : Coercing LHS to a list
5: In qobj$pvalue <- pvals : Coercing LHS to a list

The first collumn is FDR correction.  Results should survive at least q=0.1 correction to be considered to be reported. Anything lower than this (i.e. q=0.01 or 0.05 is much better). This basically means that there is a 10% chance it is a false positive (a TYPE I ERROR - finding a significant result that is actually not true).

Finally, check the output in another terminal using brain-view2.  If you have something significant then we need to check where the significance lies in terms of the area of the cortex that is increasing or decreasing!

@ brain-view2 average_lh.obj left_thickness_vs_MAOA.txt

You would need to click the top right corner in brainview, "Geometry Scene" and then click the arrow beside your heading to expand all the collumns.  These collumns represent the collumns that you had in the original line of code above, namley the output table.  So "Column 0" would represent F-stat, "Column 1" would represent (Intercept) etc. When you click a column it will load up the colours on the brain.  These colours will signify which areas are significantly different and which are not, but first, you need to fix the threshold values.  If you load up column 3 in the case above (which is "Gender") then the grey hemisphere should now change such that is has a bunch of colours everywhere. By loading collumn 3, "Gender", this asks the question: "if you hold the Group and Age constant what effect is there on Gender on Left cortical thickness?".  In the example table from above T value is present of 3.6 at 0.1 FDR.  Click the column for gender and see what values are above and below on the threshold specturm.  The postivie number in this case is 5.34 (near the red) and the negative is -3.01 (near the blue).  These are the ranges of T values that you are present.  This means that you only have T values for this ranging from +5.34 to -3.01. So since T value at 0.1 was 3.6 this means that only T values of +/-3.6 are significant.  So you need to put in the bottom number (near the blue) 3.6 and replace the -3.01.  It should now be +5.34 to 3.6.  This will show you where the increasing cortical thickness is based on gender.  NOTE THAT gender here is coded as 0 and 1 (males are 1).  Thus, this means that there is higher cortical thickness in this area. ALSO DO THE OPPOSITE, namely, place the -3.01 at the top and -3.6 at the bottom to see where the area is decreasing. NOTE that for this example, your lowest T score in your range is -3.01.  Give that anything lower than -3.6 is significant, you will not have any findings.  If the t value was in this case originally +/-2.5 and your range +5.34 to -3.01 then you would be able to look at which areas are decreasing.  After modification of these values click just below the spectral bar where there is a path "/home/robert/.config...etc" and change it to "spectral" "/home/robert/.config/MINC/textures//spectral.png".  This will show you where the activation sits.

At this point look to see across the brain where there is, if any, differences in cortical thickness.  This will be noted by the grey brain having a spectral rainbow-like heat map in areas of change.  DO NOTE THAT only areas of the cortex are valid, namely that if you have something that is in the subcortical midline of the brain (e.g. near the thalamus) this is not an actual finding and should be considered noise.  This is beacuse VWS looks for changes in the cortex, not the subcortical.  Areas like the cerebral cortex, cingulum, insula, etc. are valid.

-------------
SUMMARY
FROM START TO FINISH, IN R, WE DID:

```
gf <- read.csv('data.csv', sep=",")
gf$Age
summary(gf$Age)
gf$CIVET_ID
gf$left_thickness <- paste("/projects/robert/AD-DBS-Trial/CIVETs/ADDBS_CIVET_PreOp_native/CIVET_out_1.1.10/", gf$CIVET_ID, "/thickness/ADDBS_", gf$CIVET_ID, "_native_rms_rsl_tlink_20mm_left.txt", sep="")
gf$left_thickness
library(RMINC)
vs <- vertexLm(left_thickness ~ Age + randvalue, gf)
write.table(file="left_thickness_by_Age.txt", vs, col.names=FALSE, row.names=FALSE)
vs[is.nan(vs)]<-0
vertexFDR(vs)
```
