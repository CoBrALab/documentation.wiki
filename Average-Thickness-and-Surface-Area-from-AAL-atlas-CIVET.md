# Extract Average Thickness and Surface Area from CIVET

If you wish to obtain a CSV file with each subject's mean thickness and surface area for each of the AAL atlas regions, then this tutorial is for you.

Raihaan provided a good, but a bit messy, script to do this. It works.

## Method

* You need to specify in CIVET the use of the AAL Atlas as such:

```-surface-atlas /scratch/project/m/mchakrav/quarantine/CIVET/1.1.12/build/Linux-x86_64/CIVET-1.1.12/models/AAL_atlas_left.txt /scratch/project/m/mchakrav/quarantine/CIVET/1.1.12/build/Linux-x86_64/CIVET-1.1.12/models/AAL_atlas_right.txt```

IF YOU DON'T, IT WON'T WORK.

* Make a new directory where you will copy the thickness and sa files.

`mkdir lobe_averages`

* Copy all necessary `.dat` files: `output/surfaces/prefix_subject_lobe_areas_*_left.dat`. You can use a loop for that or whatever you wish, just make sure you copy left-right lobes and thickness-area files. 4 per subject in total.

Example:

```
for subject in AD_002 AD_003 AD_006 AD_008 AD_009 AD_010 AD_011 AD_012 AD_013 AD_014 AD_015 AD_016 AD_017 AD_018 AD_019 AD_020 AD_023 AD_024 AD_025 AD_026 AD_027 AD_030 AD_034 AD_035 AD_040 AD_043 AD_045 AD_046 AD_047 AD_048 AD_052 AD_053 AD_056 AD_057 AD_058 AD_060 AD_061 AD_064 AD_066 AD_067 AD_069 AD_070 AD_071 AD_072 AD_073 AD_074 AD_076 AD_080 AD_081 AD_083 AD_091 AD_092 AD_103 HC_001 HC_004 HC_005 HC_007 HC_021 HC_022 HC_028 HC_029 HC_031 HC_032 HC_033 HC_036 HC_037 HC_038 HC_039 HC_041 HC_042 HC_044 HC_049 HC_050 HC_051 HC_054 HC_055 HC_059 HC_062 HC_063 HC_065 HC_068 HC_075 HC_077 HC_078 HC_082 HC_084 HC_085 HC_086 HC_087 HC_088 HC_093 HC_094 HC_095 HC_097 HC_098 HC_099 HC_100 HC_101 HC_102; do cp -v output/${subject}/surfaces/addimex_${subject}_lobe_areas*.dat lobe_average/; done
```

* Get the necessary files from [here](https://github.com/egarza/civet_average_aal): `get-all.sh` and `header_good.csv`.

If you can't get them, you can just create the SH script:

```

#!/bin/bash

for file in *lobe_areas_56.57mm_left.dat; 

do 

printf "$file,"; 

while read line; 

do 

printf "${line:4:10},";

done <$file; while read line; 

do 

printf "${line:4:10},"; 

done < $(basename $file _lobe_areas_56.57mm_left.dat)_lobe_areas_56.57mm_right.dat; 

while read line; 

do 

printf "${line:4:15},"; 

done < $(basename $file _lobe_areas_56.57mm_left.dat)_lobe_thickness_tlink_28.28mm_left.dat; 

while read line; 

do 

printf "${line:4:15},"; 

done < $(basename $file _lobe_areas_56.57mm_left.dat)_lobe_thickness_tlink_28.28mm_right.dat; 

printf "\n"; 

done

```
Make sure the file definitions inside the Shell script are similar to yours (ie, 28.28 mm).

* Place `get-aal.sh`, `header_good.csv` and ALL your lobe_areas and lobe_thickness .dat files into the same folder.  

* Copy & rename `header_good.csv` and rename it according to how you want your output named.  Make sure to keep a copy of header_good.csv for future runs. The header_good.csv file has been custom made to have the labels and corresponding structures in the correct columns to line up with output from get-aal.sh, and this will be reflected in my_aal_out.csv.

Example:

`$ cp header_good.csv my_aal_out.csv`

* Run the script using the folowing:

`$ ./get-aal.sh >> my_aal_out.csv`

* After you run the script, open up my_aal_out.csv. You will now have to delete some columns that are not important. The first column is the ID of the file, DO NOT ERASE THAT. then, you delete every column WITHOUT any header.

Here is an example:

In the image below you can see my my_all_out.csv file. Notice column A has the ID of the files. Then you have 3 columns with no header (columns B, C and D), then you have column E which has a header (1, PreCG.L.SA, Left_SA_Precentral_gyrus) which has the average subject surface area. You also see column F with a header.

![](http://i65.tinypic.com/286vhh1.png)

In this example you would delete columns B, C and D. And so forth, you have to delete all columns without headers (they are 16 columns in total). Look through all the file to be sure you deleted all headerless columns.

* The output headers have all the information you need. It tells you the number in AAL atlas, the code and the name of the area, as well as the type of information being shown (SA = surface area, CT= thickness). The output CSV file has SA and CT for left and right. The first 39 columns have left lobe sa, then you get right lobe, and so forth.

* The CSV file is ready to create graphs and do statistics in R.