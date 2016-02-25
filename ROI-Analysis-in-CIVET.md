# ROI analysis in CIVET

At the moment is quite difficult due to RMINC, but Gabriel made a small workaround.

* This only works if you ran CIVET using the surface information from the AAL or any other atlas (here we used the AAL).
* You NEED to run CIVET with specifying the [AAL Atlas](https://github.com/CobraLab/documentation/wiki/AAL-Atlas), meaning you either have to specify it in your command window or in the civet_run file for Scinet as such: 

```-surface-atlas /scratch/project/m/mchakrav/quarantine/CIVET/1.1.12/build/Linux-x86_64/CIVET-1.1.12/models/AAL_atlas_left.txt /scratch/project/m/mchakrav/quarantine/CIVET/1.1.12/build/Linux-x86_64/CIVET-1.1.12/models/AAL_atlas_right.txt```

If you don't do this, it won't work.

* Take a look at the AAL readme, and figure out which ROIs are of interest, note their numbers.
* Create a "masking AAL" file, by using sed code to replace all labels not of interest with 0 in the AAL_left and AAL_right, while setting all numbers of interest to 1.

Example:

Copy the AAL_atlas TXT and rename it to MASK.

`$ cp AAL_atlas_left.txt AAL_atlas_left_mask.txt`

Repĺace every label with 1s and 0s.

```
$ sed -r -i 's/^(1)$/0/g' AAL_atlas_right_mask.txt (label 1 has to be 0 first otherwise it will pass as part of your mask)
$ sed -r -i 's/^(31|5|9|15|3|6|10|16|32|4)$/1/g' AAL_atlas_right_mask.txt (ROIs)
$ sed -r -i 's/^(27|21|25|7|11|13|23|19|69|17|57|59|61|63|65|67|49|51|53|43|45|47|55|79|81|85|89|83|87|39|33|35|29|28|26|8|12|14|24|20|70|2|18|58|60|62|64|66|68|50|52|54|44|46|48|56|80|82|86|90|84|88|40|34|36|30)$/0/g' AAL_atlas_right_mask.txt (rest of the labels)
```
* Clip the AAL_atlas_left_mask.txt files. They are too long for the next step, clip them to be 40962 lines long. This means, erase all lines beyond that number (i.e. use gedit)

* Copy all thickness and surface area (SA) individual files from the output to a new directory (i.e. `rois_thickness`)

* Use `vertstats_math` to multiply your thickness/SA files by the mask.

Example: 

Left hemisphere

Cortical Thickness

`vertstats_math -mult rois/AAL_atlas_left_mask.txt roi_thickness/addimex_AD_002_native_rms_rsl_tlink_28.28mm_left.txt -old_style_file roi_thickness/addimex_AD_002_native_rms_rsl_tlink_28.28mm_left_rois.txt`

Surely a loop is more helpful (example with my database)

```
for subject in AD_002 AD_003 AD_006 AD_008 AD_009 AD_010 AD_011 AD_012 AD_013 AD_014 AD_015 AD_016 AD_017 AD_018 AD_019 AD_020 AD_023 AD_024 AD_025 AD_026 AD_027 AD_030 AD_034 AD_035 AD_040 AD_043 AD_045 AD_046 AD_047 AD_048 AD_052 AD_053 AD_056 AD_057 AD_058 AD_060 AD_061 AD_064 AD_066 AD_067 AD_069 AD_070 AD_071 AD_072 AD_073 AD_074 AD_076 AD_080 AD_081 AD_083 AD_091 AD_092 AD_103 HC_001 HC_004 HC_005 HC_007 HC_021 HC_022 HC_028 HC_029 HC_031 HC_032 HC_033 HC_036 HC_037 HC_038 HC_039 HC_041 HC_042 HC_044 HC_049 HC_050 HC_051 HC_054 HC_055 HC_059 HC_062 HC_063 HC_065 HC_068 HC_075 HC_077 HC_078 HC_082 HC_084 HC_085 HC_086 HC_087 HC_088 HC_093 HC_094 HC_095 HC_097 HC_098 HC_099 HC_100 HC_101 HC_102; do vertstats_math -mult rois/AAL_atlas_left_mask.txt roi_thickness/addimex_${subject}_native_rms_rsl_tlink_28.28mm_left.txt -old_style_file roi_thickness/addimex_${subject}_native_rms_rsl_tlink_28.28mm_left_rois.txt; done
```

Surface Area

```
for subject in AD_002 AD_003 AD_006 AD_008 AD_009 AD_010 AD_011 AD_012 AD_013 AD_014 AD_015 AD_016 AD_017 AD_018 AD_019 AD_020 AD_023 AD_024 AD_025 AD_026 AD_027 AD_030 AD_034 AD_035 AD_040 AD_043 AD_045 AD_046 AD_047 AD_048 AD_052 AD_053 AD_056 AD_057 AD_058 AD_060 AD_061 AD_064 AD_066 AD_067 AD_069 AD_070 AD_071 AD_072 AD_073 AD_074 AD_076 AD_080 AD_081 AD_083 AD_091 AD_092 AD_103 HC_001 HC_004 HC_005 HC_007 HC_021 HC_022 HC_028 HC_029 HC_031 HC_032 HC_033 HC_036 HC_037 HC_038 HC_039 HC_041 HC_042 HC_044 HC_049 HC_050 HC_051 HC_054 HC_055 HC_059 HC_062 HC_063 HC_065 HC_068 HC_075 HC_077 HC_078 HC_082 HC_084 HC_085 HC_086 HC_087 HC_088 HC_093 HC_094 HC_095 HC_097 HC_098 HC_099 HC_100 HC_101 HC_102; do vertstats_math -mult rois/AAL_atlas_left_mask.txt roi_sa/addimex_${subject}_mid_surface_rsl_left_native_area_56.57mm.txt -old_style_file roi_sa/addimex_${subject}_mid_surface_rsl_left_native_area_56.57mm_rois.txt; done
```

Make sure the output has the flag -old_style_file or it will create it with a header.

* Use those files to do your statistics in R.

As in, make a new column with the ROI files in R.

`R> database_8_forR_noCC$left_thick_rois <- paste("/media/INP_MRI_Backup/projects/INP/conectome_inp/analysis/structural/ct2/roi_thickness/","addimex_",database_8_forR_noCC$id,"_native_rms_rsl_tlink_28.28mm_left_rois.txt", sep="")`

* Load the mask into R

* Use the "mask" file you've created in `mincFDR.mincMultiDim(....., mask=mask)` to limit FDR calculations to only that area.

`R> mincFDR.mincMultiDim(vs_rthick_rois, mask = AAL_atlas_right_mask)`

* Write the ROI data to visualize

`write.table(x=vs_lthick_rois[,"tvalue-groupHC"], col.names=FALSE, row.names=FALSE, file="ROI_test.txt")`

* The  output file (i.e. "ROI_test.txt") will have NA values in the non-ROI areas, so replace with "0".

`sed -i 's/NA/0/g' ROI_test.txt`

If all went well, you should get only the ROI data.

![](http://i63.tinypic.com/qna1hk.png)

![](http://i64.tinypic.com/4ifqeq.png)