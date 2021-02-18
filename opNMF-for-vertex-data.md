The steps below outline how to run opNMF using vertex wise outputs from CIVET. The overall process is:

1. Build input matrix - each row is a vertex, each column is a subjects data 
2. Run NMF - the matrix from 1 is the input, NMF generates two output matrices
3. Visualize components
4. Analyze weights

Most of the analysis can be run at the CIC or Niagara, although for visualization in some cases a jupyter notebook is more useful which will require either remote desktop or running some things on your laptop.

## 1. Sort your demographics spreadsheet by age
For the analysis, it is convenient to have your demographic spreadsheet sorted by age. This can make certain major trends (e.g. CT decrease with age) easily visible and that can be a nice sanity check after building matrices. The following script can be used:

```/data/chamal/projects/raihaan/projects/misc/nmf_vertex/bin/sort_sheet.py```

Copy the script and it can be run as follows:
```
module load anaconda/5.1.0-python3 #this is needed to run any of these python scripts at cic
python sort_sheet.py $input.csv $agevariable $output.csv
```
Where $agevariable = the name of the column listing ages in your spreadsheet, $input.csv = your spreadsheet, and $output.csv = the name of the new .csv you want to create. Alternatively, you can do this in R, whichever you prefer.

## 2. Extract cortical data
For each of your metrics, you need to build a vertex x subject matrix. Then you’ll need to normalize and concatenate the data to build your input matrix.

The following script is written to extract CT data: ```/data/chamal/projects/raihaan/projects/misc/nmf_vertex/bin/sample_extract_ct.py```

Copy this script to your project folders. You also need the civet mask files which denote ‘valid’ vertices (invalid vertices are those on the medial wall). The script uses this file to only extract vertices with valid data and put them into your matrix. Otherwise, NMF would be operating on vertices with unreliable data and this would distort your results. The mask files are at the CIC, copy them to your folder as well:
```
/opt/quarantine/resources/CIVET/CIVET_2.0_mask_left_short.txt
/opt/quarantine/resources/CIVET/CIVET_2.0_mask_right_short.txt
```
You need to modify some lines of the sample_extract_ct.py script, lines which point to demographic files, mask files, and cortical thickness files, as well as a line that references the ‘subject id’ column of your spreadsheet. These lines are marked in the script with a “#MODIFY’ comment - modify the lines as described by each comment. For example, line 20 should read:
df_sorted = pd.read_csv('/path/to/your/sorted/csv/’) after your modification. Once completed all modifications, you can run the script:
```
python sample_extract_ct.py
```
The script should will output 3 .mat files - one for each of left ct, right ct, and whole brain CT. After extracting CT data, create copies of the sample_extract_ct.py script for each of your other variables (eg sample_extract_sa.py). Modify these scripts to instead point to the surface area or other metric files. Eg take a look at line 37 in the script:
```
fname="../civet/thickness/oxmg_" + str(row) + '_Struct_N_defaced_native_rms_rsl_tlaplace_30mm_left.txt'
```
This is pointing to a thickness file. For your SA script, it should be adjusted to instead point to the surface area files. If you look through the script, the following lines would need to be edited in similar fashion: 37, 43, 50, 56. The script is also hardcoded for a particular filename which you should change. Else, your output SA files will overwrite your already created CT files. Check the following lines for this: 73, 74, 79, 80, 90, 91

You should also change some variable names. Eg line 38 creates a variable ‘left_ct’. You could leave this for SA or curvature, as it's just a text string. But for clarity, you should change all left_ct to left_sa, and same for right. (Hint: use find and replace tools in nano or vi for this instead of changing each variable)

After creating your new scripts, run them in the same fashion as the sample_extract_ct.py script.

## 3. Build multivariate NMF input
The next step is to concatenate each of the wholebrain*raw.mat files you created in step 3 - ie paste the wholebrain_ct, wholebrain_sa, etc files together. When using different metrics, you also have to zscore each metric before concatenating together. The following script is a sample script that loads in each of the files created in step 3, zscores and shifts each so everything is non negative and on the same scale, and concatenates them side by side:

/data/chamal/projects/raihaan/projects/misc/nmf_vertex/bin/sample_build_nmf_zall_matrix_vertex.py

Copy it to your project folder and modify the necessary lines. The script can than be run with:
```
python sample_build_nmf_zall_matrix_vertex.py $output.mat
```
Where $output.mat is the output file you want to create - name it something that reflects the nature of the data (it should be clear that the file contains ct, sa, curvature data and has been zscored)

## 4. Run opNMF on Niagara

The next step is to run NMF using the wholebrain matrix created in step 2 as input. Upload the whole brain .mat file you created to Niagara. The following script (located on Niagara) can be copied to your project folder on Niagara and then used to run NMF:
```/scratch/m/mchakrav/patelmo6/pnmf_bin/generic_niagara_pnmf```

The script takes in 3 arguments in order - input matrix, k, output filename
Modules needed for octave on niagara are:
```
module load cobralab/2019b #this should also load octave/5.2.0 and qbatch which are also needed. Use module list to confirm
```
To run the script, the following would work:
```
octave generic_niagara_pnmf $wholebrain.mat $k $output.mat
```
Where $wholebrain.mat = the .mat file you created in step 3 while CT data for every subject, $k = the number of components. Later you will use a stability analysis to select this number, for now just choose 10. $output.mat = the output file containing nmf outputs, set this to whatever you like so long as it has a .mat extension.

Create a joblist containing the octave command and submit it using qbatch. Use a walltime of 4 hours (I think it will take much less than this, but just in case).
For example, if your octave command is 
```
octave generic_niagara_pnmf wholebrain_ct.mat 10 nmf_results_wholebrainct_k10.mat
```
You want to create a file called joblist which contains only the command above (ie joblist is 1 line). E.g.:
```
echo octave generic_niagara_pnmf wholebrain_ct.mat 10 nmf_results_wholebrainct_k10.mat > joblist
```
Then run:
```qbatch -w 2:00:00 joblist```

Note: Full analysis of NMF outputs should only be completed after stability analysis. It can be helpful to run a test with an arbitrary selection of number of components prior to stability analysis (eg to identify any processing issues), but refrain from any post hoc analyses until stability is assessed.

## 5. Visualize Components

After nmf is complete, you will have a W matrix contained in the output .mat file that contains the component scores of every voxel. IF you map these back to a .txt file, you can visualize the spatial patterns using brainview/Display. Copy the following script which you can use to create a .txt file containing the component scores for every voxel:

```/data/chamal/projects/raihaan/projects/misc/nmf_vertex/bin/mat_to_brainview.py```

Open up the script at modify the lines marked with #MODIFY to point to the correct files. Create an output directory, then ,the script can be run as follows:
```
python mat_to_brainview.py $nmfresults.mat $output_directory
```
Where $nmfresults.mat = the output .mat file from step 3 and $output_directory = the folders where you want the outputs to go. The script should output two files:
left_k${componentnumber}.txt"
right_k${componentnumber}.txt"

So for 10 components you should have e.g. left_k10.txt. This file is like an R stats output file. It has 1 line for every vertex, and one column for every component. You can use a .obj file and this .txt file to look at your results using brainview. The .txt files also contain an additional column containing a clustering derived from the component scores. The clustering is a ‘winner take all’ clustering - so for every vertex, find the component with the highest score, then assign that vertex to that cluster. So, for 10 component analysis you will have 11 total columns to view.

## 6. Plot component weights, extract to csv
In addition to looking at the spatial components on the brain, you can also view a plot of the weightings. This tells you whats happening in each component. Similar to the plotting of the input matrix in step 2, there is a script that can be used to plot:

```/data/chamal/projects/raihaan/projects/misc/nmf_vertex/bin/plot_Hweights.py```

Copy it to your project folder, then you can run:
```
module load anaconda/5.1.0-python3 #skip if already loaded
python plot_Hweights.py $nmfoutput.mat Hweights.png
```
Where $nmfoutput.mat = the output file from your nmf run in step 3.

If you instead want to plot the vertex wise component scores, you can use the script ```/data/chamal/projects/raihaan/projects/misc/nmf_vertex/bin/plot_Wscores.py```
In similar fashion to the plot_Hweight.py script. Make sure to change the output file .png name when you run it

You can convert the nmf .mat results to a csv containing the H weights for each subject, so that you can then run linear models/PLS/other analyses. The following script can do this

```/data/chamal/projects/raihaan/projects/misc/nmf_vertex/bin/make_pls_sheets.py```

Copy it to your project folder, and modify necessary lines. Make sure you point it to the .mat file of the nmf results of interest (line 41). The script outputs two .csv files by default - one which contains the H weights appended to your full input spreadsheet, and another containing just subject ID column and nmf weight data only. The latter is useful for PLS analysis where you only want select columns, but the former would likely be more useful for linear models. You can edit the names of these output files by modifying lines 47 and 63 respectively. To run the script, modify lines and then
```
python make_pls_sheets.py
```

## 7. Run Stability Analysis

The instructions in 4-6 above assume you have a number of components selected or are experimenting with a certain number. To select for your full analysis a stability analysis is used. Stability analysis involves running NMF of various ‘splits’ of data at varying granularities (i.e. varying number of components). The premise is to split your data into two equal sized groups, run NMF on each, and look at the similarity of the output components. High similarity -> the components across diff subsets of participants at this granularity are similar -> high stability. 

For a more rigorous assessment, ten ‘splits’ of data are created. In each split, you have two subsets of non overlapping participants (stratified by key variables such as age, sex, disease group). Example:
splitA_0
splitB_0
splitA_1
splitB_1
..
splitA_4
splitB_4

The participants in splitA_0 are completely different from those in splitB_0. The participants in splitA_0 are not identical to those in splitA_1 or splitB_1, but there will be some overlap. The participants in splitA_1 are completely different from splitB_1.

The components between splitA_0 are compared to those from splitB_0, those from splitA_1 to those from splitB_1, etc. 

## 7.1 Build input matrices for splits

Each of the splits described above need an input matrix which will be subject to NMF. The following script can be used to create these:
```
/data/chamal/projects/raihaan/projects/misc/nmf_vertex/bin/define_splits.py
```
Copy it to your project folders. This script uses demographic information you provide to create stratified splits of data (ie ensure that the age distribution is similar across splits), and build a zscored and shifted multimodal input matrix for each. Modify the lines noted in the script, pay particular attention to lines 20-23 where you define the variables to stratify by. This should likely be age and sex, potentially disease group if applicable as well. Also note line 99 which says to comment out or delete the for loop if you are only using one metric. The loop at line 99 is cycling through each metric, so if only using CT this should be commented out or deleted.

The script will create a folder ‘stability_splits’ with files a_0.mat, b_0.mat,....a_4.mat, b_4.mat containing the input matrices for stability.
```
module load anaconda/5.1.0-python3 #skip if already loaded
python define_splits.py
```

## 7.2 Run opNMF for each split

Next, run nmf as in step 3 for each of the 10 splits, at each granularity of interest. For practicality, you may choose to analyze every 2 granularities (eg k=2,4,6,8) as opposed to every single granularity. Upload the .mat splits created in 7.1 to niagara in order to run opNMF on them.

On Niagara, build a joblist to run nmf, eg:
```
#create output folders
mkdir stability_outputs
for k in $(seq 2 2 20);
do
mkdir -p stability_outputs/k${k}
done

for k in $(seq 2 2 20); 
do 
for split in $(seq 0 9);
do 
echo octave generic_niagara_pnmf stability_splits/a_${split}.mat $k stability_outputs/k${k}/a_${split}.mat
echo octave generic_niagara_pnmf stability_splits/b_${split}.mat $k stability_outputs/k${k}/b_${split}.mat
done 
done > stability_joblist
```
This will create commands to run an nmf for every other granularity from k=2 to k=20 components across 10 splits of data and save the corresponding .mat files in the output directory. Adjust the loop to create commands for higher granularities if applicable. Then submit your stability jobs:
```
> qbatch -c10 -j10 -w 10:00:00 stability_joblist
```
## 7.3 Extract stability metrics
After nmf for each split is complete, you can calculate the similarity of the outputs to determine the spatial stability at each granularity. This involves correlating the voxel wise similarity of component scores between splitA_0 and splitB_0, and between splitA_1 and splitB_1, etc etc

The following script loads in your computed NMF results, computes the necessary correlations, and saves outputs to a .csv file for future plotting

```/data/chamal/projects/raihaan/projects/misc/nmf_vertex/bin/compute_stability_corr.py```

Copy it to your project folders. I suggest actually uploading it to Niagara and running this step there, as all your nmf stability results will already be on Niagara. Modify the necessary lines. Note that in the above script, it is referencing all the .mat files created in 6.2 so adjust the appropriate paths to point to those files depending on how you named them.

The script can be set up to operate on different granularities individually - i.e. compute stability at k=2 only or k=4 only, etc, and so needs to be run once for each of the granularities of interest. This is because it can take a while to run, so doing 2,4,6,8,......20 for example at once would be a very long job. The script can be run as follows:
```
module load cobralab/2019b
python compute_stability_corr.py $k
```
Where $k = granularity of interest.

Create a joblist to run the above script at each granularity for which you computed split nmf results in 6.2. For example, if you did 2 - 20 at intervals of 2, the following could work:
```
module load cobralab/2019b
for k in $(seq 2 2 20); do echo python compute_stability_corr.py $k;done > joblist_compute_stability
qbatch -w 2:00:00 -c 1 -j 1 joblist_compute_stability
```
This should output 1 csv file for each granularity, in a folder named stability_correlations. After the above jobs run, combine all these outputs to one csv file:
```
cd stability_correlations
ls #should see 1 csv file for each granularity
#grab the header/col names and store in stability_metrics.csv, which will contain stability metrics for all granularities
head -n1 stability_corr_k2.csv > stability_metrics.csv 
#for each of the stability_corr_k*csv files you have, grab the data and append to stability_metrics.csv. They should all be 11 lines long - header plus 1 line for each split, so tail -n10 should do
for k in $(seq 2 2 20);
do 
tail -n10 stability_corr_k${k}.csv >> stability_metrics.csv
done
```
## 7.4. Plot Stability

After obtaining the .csv with stability metrics, use it to plot the compute stability. The script below can be used to create this plot. Download your .csv to the CIC and copy the following script:

```/data/chamal/projects/raihaan/projects/misc/nmf_vertex/bin/plot_stability_general.py```

It can then be run as follows:
```
module load anaconda/5.1.0-python3 #skip if already loaded
python plot_stability_general.py $stabilitycorrelations.csv $stabilityplot.png
```
Where $stabilitycorrelations.csv = the .csv file created in step 7 and $stabilityplot.png = the output file name for the plot (must be a .png file)

