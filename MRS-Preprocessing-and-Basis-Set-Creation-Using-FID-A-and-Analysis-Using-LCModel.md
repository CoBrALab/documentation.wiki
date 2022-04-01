The following page describes how to:
1. Preprocess GE and SIEMENS PRESS data using FID-A
2. Preprocess SIEMENS SPECIAL data using FID-A
3. Simulate basis sets for GE and SIEMENS data using FID-A
4. Perform analyses using LCModel
5. Alternative method for preprocessing data with FID-A and analysing it with LCModel (Lani)
   Demonstrated on Bruker PRESS

The FID Appliance (FID-A) is an open-source software package developed by Dr. Jamie Near. FID-A can be used to simulate MRS experiments, design and analyze radiofrequency pulses, and process MRS data. The citation for FID-A is: 

```
Simpson, R., Devenyi, G. A., Jezzard, P., Hennessy, T. J. & Near, J.
Advanced processing and simulation of MRS data using the FID appliance (FID-A)-An open source, MATLAB-based toolkit.
Magn. Reson. Med. 77, 23–33 (2017).
```

FID-A can be freely downloaded at http://www.github.com/CIC-methods/FID-A, wherein instructions to do so can be found as well. The FID-A software package consists of four toolboxes: the stimulation toolbox, the RF-pulse toolbox, the input-output toolbox, and the processing toolbox. Also, FID-A comes with a very detailed manual on its use, example run scripts, and example data. 

Notably, the steps below necessitate the download of MATLAB as well, as FID-A is primarily MATLAB command-line based. Remember to add FID-A and your data directory to your MATLAB path; this can be done using `addpath(genpath(‘Enter full path to FID_A directory’));` 

# Preprocessing GE PRESS data using FID-A
A proposed organization for your data is for each subject to have a folder within which each MRS voxel (e.g. acc, caudate, dlpfc) has a subfolder. Within each of these subfolders is a P*.7 file. 

Generally, once navigating to the path within which the desired P-file is located, a single P*.7 file can be preprocessed in FID-A using the 'run_pressproc_GEauto.m' script by running:
`[out,outw] = run_pressproc_GEauto('P*.7')`. Note that * would be replaced by the actual P-file name (e.g. P11776.7). 

This generates 'out' and 'out_w' in your workspace, which can be viewed by `op_plotspec(out);` and `op_plotspec(out_w);`. 'out' and 'out_w' are outputs of 'run_pressproc_GEauto'; 'out' is the fully processed water suppressed data, while 'out_w' is the fully processed water unsuppressed data. Notably, for GE P-file data, the raw data for both water suppressed and water unsuppressed acquistions are contained within the same P-file.

Also, in the directory within which your P-file exists, two other new files are created: P*.7_lcm and P*.7_w_lcm, representing water suppressed and unsuppressed data, respectively. Notably, these files are in LCModel raw format and will be used below for LCModel analyses.

Finally, after running 'run_pressproc_GEauto', a folder called 'report' will be generated, which contains an html file outlining the results of each processing step. 

### To collect FWHM and SNR
Full-width at half maximum and signal-to-noise ratio are two measures of spectral quality. These indices can be collected immediately after running 'run_pressproc_GEauto.m', since the 'out' and 'out_w' variables will already be in the workspace. 

However, if you forget to collect these measures for a particular dataset and you no longer have 'out' and 'out_w' in your workspace, you can bring them back into your workspace by loading in the 'P*.7_lcm' files through `out=io_readlcmraw('P33792.7_lcm','dat');`. 

Linewidth and SNR can be extracted by running `[lw,snr]=run_getLWandSNR(out)`. If you wish to collect these variables individually, you can do so as well by running `SNR=op_getSNR(out);` or`LW=op_getLW(out);`.

### Some obstacles I encountered while preprocessing GE PRESS data using FID-A
1. If the steps above are not working for you, check the value for 'rdbm_rev_num' that appears in your workspace. You can determine this by putting a stopper on 'GELoad.m' found in 'inputOutput/gannetTools' after 'switch num2str(rdbm_rev_num)'. Ensure that the value that you are getting for 'rdbm_rev_num' (e.g. 20.0060) is captured within the 'GELoad.m' script as a 'case'. 

2. If your spectra look inverted, it may be related to a phase shift. This issue can be explored further and potentially addressed by using 'op_autophase',  'op_alignAllScans_fd', and/or 'op_removeWater'. 

### A MATLAB script to run several subjects and voxels
To run several subjects and/or voxels at once, a MATLAB script can be found locally at `/data/chamal/projects/erics/erics_mrs_scripts/Preprocessing_GE_PRESS.m`. Any edits or suggestions to optimize this script further would be appreciated. 

The contents of the script, which preprocesses the data and gathers both FWHM and SNR (two measures of spectral quality), are as follows. Of note, here there were two voxels (acc, caudate), so the code repeats:
```
subject = dir('/home/eric/data/Multi_Site_MRS_SCZ_Study/Raw_Data/CAMH/*'); 
OUT_acc_database = cell(length(subject)-2,3);
base_dir = pwd;
%% Step1
for i = 3:length(subject)
    P_files = dir([subject(i).folder,'/',subject(i).name,'/acc/P*.7']); 
    if ~isempty(P_files) 
        cd(P_files(1).folder)
        eval(['[out,outw] = run_pressproc_GEauto(''',P_files(1).name,''');']);
        OUT_acc_database{i-2,1} = out;
        OUT_acc_database{i-2,2} = outw;
        OUT_acc_database{i-2,3} = subject(i).name;
    end
end
%% Step2
OUT_op = cell(size(OUT_acc_database,1),1);
OUT_op_name = cell(size(OUT_acc_database,1),1);

for i = size(OUT_op,1):-1:1
    OUT_op{i,1} = OUT_acc_database{i,1};
    OUT_op_name{i,1} = OUT_acc_database{i,3};
    if isempty(OUT_acc_database{i,1})
       OUT_op(i,:) = [];
       OUT_op_name(i,:) = [];
    end
end
op_plotspec(OUT_op');
%% Step3
Alldata_ACC = cell(length(OUT_op)+1,3);
Alldata_ACC{1,1} = 'ACC';
Alldata_ACC{1,2} = 'FWHM';
Alldata_ACC{1,3} = 'SNR';

for i = 1:size(OUT_op,1)
    [lw,snr]=run_getLWandSNR(OUT_op{i,1});
    Alldata_ACC{i+1,1} = OUT_op_name{i,1};
    Alldata_ACC{i+1,2} = lw;
    Alldata_ACC{i+1,3} = snr;
end

%% _///////////////___
OUT_caudate_database = cell(length(subject)-2,3);

%% Step1
for i = 3:length(subject) 
    P_files = dir([subject(i).folder,'/',subject(i).name,'/caudate/P*.7']); 
    if ~isempty(P_files) 
        cd(P_files(1).folder)
        eval(['[out,outw] = run_pressproc_GEauto(''',P_files(1).name,''');']);
        OUT_caudate_database{i-2,1} = out;
        OUT_caudate_database{i-2,2} = outw;
        OUT_caudate_database{i-2,3} = subject(i).name;
    end
end
%% Step2
OUT_op = cell(size(OUT_caudate_database,1),1);
OUT_op_name = cell(size(OUT_caudate_database,1),1);

for i = size(OUT_op,1):-1:1
    OUT_op{i,1} = OUT_caudate_database{i,1};
    OUT_op_name{i,1} = OUT_caudate_database{i,3};
    if isempty(OUT_caudate_database{i,1})
       OUT_op(i,:) = [];
       OUT_op_name(i,:) = [];
    end
end
op_plotspec(OUT_op');

%% Step3
Alldata_caudate = cell(length(OUT_op)+1,3);
Alldata_caudate{1,1} = 'caudate';
Alldata_caudate{1,2} = 'FWHM';
Alldata_caudate{1,3} = 'SNR';

for i = 1:size(OUT_op,1)
    [lw,snr]=run_getLWandSNR(OUT_op{i,1});
    Alldata_caudate{i+1,1} = OUT_op_name{i,1};
    Alldata_caudate{i+1,2} = lw;
    Alldata_caudate{i+1,3} = snr;
end

cd(base_dir)
```
### What should I look for in the 'report' folder?
In the 'report.html' generated in the 'report' folder, there are a few figures to view. After correction, we'd expect the multi-coil combination to render everything in-phase. Also, bad averages will be removed, depending on the threshold set in run_pressproc_GEauto.m (note that this threshold can be altered by manipulating 'nsd' within this .m file). Additionally, in the spectral registration figure, lines should be thinner after correction. 

# Preprocessing SIEMENS PRESS data using FID-A
The steps here are generally similar to those detailed above for GE PRESS data. However, there are two notable differences. First, SIEMENS MRS data in the twix format has two .dat files (one water-suppressed and one water-unsuppressed), in contrast to GE MRS data, which had one P-file. 

Thus, a proposed data organization for such analyses is for each subject to have their own folder, within which is another set of two folders named as 'something' and 'something_w' (e.g. 'test' and 'test_w'). The names of these folders is up to you. Put your water suppressed .dat file into the 'test' folder and your water unsuppressed .dat file into the 'test_w' folder. 

Second, the other major difference from above will be the use of `run_pressproc_auto.m` as the .m file. Unlike above, here, the name of the folder containing the water-suppressed .dat file ('test' from the above example) is specified: `run_pressproc_auto.m('test')`.

As above, this will generate a 'report' folder, and water-suppressed and water-unsuppressed data files. The 'report' folder and the water-suppressed data file will both be within the 'test' folder, whereas the water-unsuppressed data file will be within the 'test_w' folder. These data files can be imported directly into LCModel for analysis. 

I have not made a script for running multiple subjects/voxels for this yet, but will do so soon.

# Preprocessing SIEMENS SPECIAL data using FID-A
The data organization for preprocessing SIEMENS SPECIAL data using FID-A is similar to that of SIEMENS PRESS data detailed above. There are two raw .dat files. We organize these into two folders named as 'something' and 'something_w' (e.g. 'special' and 'special_w'). 

Next, we use the 'run_specialproc_auto.m'. To run one subject with the folder names detailed above, we would navigate to the directory within which the folders exist and run `run_specialproc_auto('special')`. This generates a 'report' folder and a water-suppressed data file named 'special_lcm' within the 'special' directory, as well as a water-unsuppressed data file named 'special_w_lcm' within the 'special_w' directory. These new data files are ready for analysis by LCModel. 

### A MATLAB script to run several subjects
To run several subjects at once, a MATLAB script can be found locally at `/data/chamal/projects/erics/erics_mrs_scripts/Preprocessing_SIEMENS_SPECIAL.m`. Any edits or suggestions to optimize this script further would be appreciated. 

The contents of the script, which preprocesses the data and gathers both FWHM and SNR, are as follows:
```
subject = dir('/home/eric/data/PRISMA_T_RT/*');
OUT_database = cell(length(subject)-2,3);
base_dir = pwd;
%% Step1
for i = 3:length(subject) 
    SPECT_files = dir([subject(i).folder,'/',subject(i).name,'/special']);
    if ~isempty(SPECT_files) 
        eval(['[out,outw] = run_specialproc_auto(''',SPECT_files(1).folder,''');']);
        OUT_database{i-2,1} = out;
        OUT_database{i-2,2} = outw;
        OUT_database{i-2,3} = subject(i).name;
    end
end
%% Step2
OUT_op = cell(size(OUT_database,1),1);
OUT_op_name = cell(size(OUT_database,1),1);

for i = size(OUT_op,1):-1:1
    OUT_op{i,1} = OUT_database{i,1};
    OUT_op_name{i,1} = OUT_database{i,3};
    if isempty(OUT_database{i,1})
       OUT_op(i,:) = [];
       OUT_op_name(i,:) = [];
    end
end
op_plotspec(OUT_op',0.2,4.2);
%% Step3
Alldata = cell(length(OUT_op)+1,3);
Alldata{1,1} = 'Subject';
Alldata{1,2} = 'FWHM';
Alldata{1,3} = 'SNR';

for i = 1:size(OUT_op,1)
    [lw,snr]=run_getLWandSNR(OUT_op{i,1});
    Alldata{i+1,1} = OUT_op_name{i,1};
    Alldata{i+1,2} = lw;
    Alldata{i+1,3} = snr;
end
```
# Simulating basis sets for GE PRESS data using FID-A
To simulate a basis set to be used within LCModel analysis, the steps are as follows (using 'Lac', representing lactate, as an example). First, the metabolite is stimulated by running `out=run_simPressShaped_fast('Lac')`. Next, we adjust it to ensure its compatibility with LCModel by running `outmove=op_movef0(out,(4.65-2.3)*127)`. Finally, we write it back (to our working directory) as a .RAW file by running `[~]=io_writelcmraw(outmove,'Lac.RAW','Lac')`. 

A script to do this for several metabolites at a time can be found locally at `/data/chamal/projects/erics/erics_mrs_scripts/basis_set_sim_GE.m`. For this script, prepare an excel file listing the metabolites that you want simulated. When you run this script, you are prompted to select a file; all the metabolites in your file are then simulated, prepared for LCModel, and written back to your working directory as .RAW files. 

The contents of the script are:
```
[file,direct] = uigetfile('');
[num,txt,raw] = xlsread(fullfile(direct,file));

metab = txt(:,1);
OUT_table = cell(length(txt),1);

%Simulate Reference peak:
ref = run_simPressShaped_fast('Ref');
ref = op_movef0(ref,(4.65-2.3)*127);

for i=1:length(txt)
	metab = txt{i,1};
	out = run_simPressShaped_fast(metab);
	outmove = op_movef0(out,(4.65-2.3)*127);
    outmove=op_addScans(outmove,ref);
	[~] = io_writelcmraw(outmove,[metab,'.RAW'],[metab]);
	OUT_table{i,1} = outmove;
end
```

### Additional requirements to simulate GE PRESS basis sets using FID-A
1. The refocusing pulse waveform 'GEref.pta' needs to be added and referenced appropriately in INPUT PARAMETERS in 'run_simPressShaped_fast.m'. 

2. If a 137 degree flip angle is used for data acquisition, appropriate alterations are necessitated in 'io_loadRFwaveform.m' to adjust for this. In speaking to Dr. Near about this, he has indicated that he will add the modified version of 'io_loadRFwaveform.m' to the repository. Thus, modification may not be necessary but utilizing the proper version of this .m is. 

3. In 'run_simPressShaped_fast.m', the values of the following INPUT PARAMETERS should be adjusted: refTp (duration of refocusing pulses), Npts (number of spectral points), sw (spectral width), Bfield (field strength), lw (linewidth), thkX and thkY (slide thicknesses of refocusing pulse), fovX and fovY (size of FOV), nX and nY (number of grid points to simulate), tau1 and 2 (TE for first and second spin echo), and refPhCyc1 and 2 (phase cycling steps for 1st and 2nd refocusing pulse).

4. In 'run_simPressShaped_fast.m', the line `refRF=io_loadRFwaveform(refocWaveform,'ref',0);` was changed to `refRF=io_loadRFwaveform(refocWaveform,137,0);`.

5. Ensure that you have the following MATLAB toolboxes: statistics and machine learning toolbox, parallel computing toolbox, signal processing toolbox, and curve fitting toolbox. 

6. A reference peak needs to be provided. 
Notably, Dr. Near has generated a reference peak spin system called "Ref0ppm" and uploaded it into the FID-A repository on GitHub. So, `load spinSystems.mat` OR `load Ref0ppm`. Then, run your simulation program using "Ref0ppm" as the specified metabolite and it will do the simulation for that peak. Finally, once it is simulated, the reference peak can be added to all of the other simulated peaks using (for example in the case of glutamate): `simGlu=op_addScans(simGlu,simRef);`

# Simulating basis sets for SIEMENS PRESS data using FID-A
These steps are very similar to those detailed above for GE PRESS data. A script can be found locally at `/data/chamal/projects/eric/erics_mrs_scripts/basis_set_sim_siemens.m`. For this script, prepare an excel file listing the metabolites that you want simulated. When you run this script, you are prompted to select a file; all the metabolites in your file are then simulated, prepared for LCModel, and written back to your working directory as .RAW files. 

The contents of the script are:
```
[file,direct] = uigetfile('');
[num,txt,raw] = xlsread(fullfile(direct,file));

metab = txt(:,1);
OUT_table = cell(length(txt),1);

%Simulate Reference peak:
ref = run_simPressShaped_fast('Ref');
ref = op_movef0(ref,(4.65-2.3)*127);

for i=1:length(txt)
	metab = txt{i,1};
	out = run_simPressShaped_siemens_fast(metab);
	outmove = op_movef0(out,(4.65-2.3)*127);
    outmove=op_addScans(outmove,ref);
	[~] = io_writelcmraw(outmove,[metab,'.RAW'],[metab]);
	OUT_table{i,1} = outmove;
end
```
Of note, as above, 'run_simPressShaped_siemens_fast.m' (a .m file made by altering 'run_simPress_Shaped_fast.m') should be edited accordingly. Particularly, the 'refocWaveform' needs to be a correct .pta file. 

# Making a basis set using LCModel
Important note for first-time users!
The first time you want to use LCModel you must copy the directory from another one, for example: 
```rsync -avz /home/cic/cuplan/.lcmodel [YOUR HOME DIRECTORY]```

By now, you have simulated all of your metabolites, which exist as .RAW files in your working directory. Now it is time to turn them into a basis set to be used for analysis. For this, you can use LCModel's makebasis function. At the CIC, to utilize LCModel, you need access from Dr. Near and to be on ciccs10.  

An example of the .in file you need to perform this task can be found at /data/chamal/projects/eric/erics_mrs_scripts/makebasis.in. Adjust $seqpar and $nmall to your data. Of note, the dwell time (deltat) should match the dwell time of the simulated metabolites in MATLAB, not that of your data. Also, edit all of the 'filraw' lines in $nmeach and add/remove any stimulated metabolites that you have or do not have. 

Once your makebasis.in file is prepared, run the makebasis command in this way: `~/.lcmodel/bin/makebasis < makebasis.in`. Make sure you are in the top-level directory on ciccs10. 

This generates a .basis and a .ps file, the former of which will be used in the next step.

# Analyzing MRS Data with LCModel
Now, we have preprocessed data and a basis set, and it's time to analyze our data. To do so through the terminal, we use .control files. Some examples of .control files can be found locally at /home/cic/plieri/.lcmodel/controlfiles. Within a .control file, edit 'FILBAS', 'FILPS', 'FILTAB', 'FILH20', and 'FILRAW' to reflect the path to the .basis filename generated by the previous step, the output .ps filename, the output .table filename, the water-unsuppressed data filename, and the water-suppressed data filename, respectively. Also, other parameters need to be edited such as HZPPM, DELTAT, and NUNFIL, which represent the field strength in hz, the dwell time (1/spectralwidth), and the data points used, respectively. Finally, options such as water-scaling (dows) and eddy-current correction (DOECC) can be selected. 

To run LCModel using a .control file do: `~/.lcmodel/bin/lcmodel < controlfile.control`

If you want to run multiple subjects at a time, a .sh can be used; a few can be found within /home/cic/plieri/.lcmodel/controlfiles. Edit the parameters of this file and then run a simple loop such as the one below to run all your subjects at once:
```
for file in /data/chamal/projects/eric/studies/Multi_Site_MRS/preprocessed/CAMH/acc/*; do ./run_lcmodel.sh $(basename $file) maintest lcm; done
```
This generates .ps and .table outputs, the former of which is used to visualize the spectral fits, residuals, and baselines. 

# Extracting data from .table files
The values of your analyzed spectra can be extracted from .table files. To do so, the following can be edited accordingly depending on the information you want to extract:
```
for f in $(ls -d TRT*); do echo ${f}; for Se in $(ls -d ${f}/lcm_out); do Exam=$(cat ${Se}/*table|grep Exam); FWHM=$(cat ${Se}/*table|grep FWHM); Glu=$(cat ${Se}/*table|grep Glu); Gln=$(cat ${Se}/*table|grep Gln); GABA=$(cat ${Se}/*table|grep GABA); GSH=$(cat ${Se}/*table|grep GSH); Ins=$(cat ${Se}/*table|grep Ins); NAA=$(cat ${Se}/*table|grep NAA); GPCPCh=$(cat ${Se}/*table|grep GPC+PCh); CrPCr=$(cat ${Se}/*table|grep Cr+PCr); echo ${f} ${Exam} ${FWHM} ${Glu} ${Gln} ${GABA} ${GSH} ${Ins} ${NAA} ${GPCPCh} ${CrPCr}>>./TRTMRS; >>./TRTMRS; done; done

Now you can organize your data in a .csv, perform whatever quality control cutoffs you wish (e.g. %SD, SNR, FWHM), and do statistical tests on your data!

### # 5. The following section describes an alternative process with slight differences to Eric's protocols as used on Bruker PRESS data
First, get your data from the Bruker

`rsync -avz /data/chamal/Bruker_7T_animal_scans/nmr/[SCANS] [your directory]`

Within each of these you will have a folder corresponding with the water unsupressed acquisition and one corresponding with the water supressed acquisition. You must know the order of scans during acquisition. If you do not know which is which, check the method files within the folders.
Change the name of the water-supressed folder to "press" and the name of the water unsupressed to "press_w".

Next, open matlab version R2012a
`module load matlab/R2012a`
`matlab`

Start a new script, adding the paths as follows (instructions for downloading FID-A at the top)
Matlab:
```Matlab
%Add the paths to fid-a and data
addpath(genpath([FID-A]));
addpath(genpath([WD of your data])
%if you cd to one of the data folders you copied, the following script will preprocess the bruker data (PRESS sequence)```
[out, out_w]=run_pressproc_brukAuto('press', 'press_w');
%You can visualize out and out_w as spectra as follows:
op_plotspec(out,0.2,4.2,'Frequency','Signal Amplitude');
op_plotspec(out_w,3.5,5.5,'Frequency','Signal Amplitude');
%this returns the linewidth
[FWHM]=op_getLW(out);
%this returns the SNR
[SNR] = op_getSNR(out);
%Now we will write the spectra out for LCModel format:
%Make sure you know your TE (mine is 8.5)
[RF] = io_writelcm(out,'press_lcm',8.5);
[RF_w] = io_writelcm(out_w, 'press_w_lcm', 8.5);
```

You can combine all of the steps into a script in order to process multiple subjects at once, as can be seen in the example script
located at: /data/chamal/projects/lani/MIA_lani/mrs/preprocessing/mrs_preprocessing.m

For my mouse data and for other rodent data collected at the CIC, it turns out processing may not always benefit the spectra. This is in part because they (compared to human data) can be so noisy that in attempting to align averages, the algorithm ends up aligning noise instead. To test if this is the case, Jamie has written a script that outputs both the processed and unprocessed spectra, then computes the Peak height/FWHM for both spectra, where a higher ratio indicates a better scan. Whichever scan has the higher ratio is written out to LCModel format to be analyzed. The script can be found here: /data/chamal/projects/lani/MIA_lani/mrs/preprocessing/run_pressproc_brukAuto_threshold.m

After you have completed preprocessing, as described above, you will create a basis-set to quantify the data with LCModel. 
module load matlab/R2014a #I think our license expires with newer versions of matlab

## Making a basis set
1. Edit /data/chamal/projects/lani/rotation_3/FID-A-master/exampleRunScripts/run_simExampleBasisSet.m to fit your data (in your FID-A-master folder)
    Change ref = ‘n’ to ref = ‘y’ in run_simExampleBasisSet.m to add a reference peak at 0ppm.
2. Mine is saved in /data/chamal/projects/lani/MIA_lani/mrs/mrs_scripts/run_simExampleBasisSet_8_5.m
3. Before running this file, make sure you have run addpath(genpath('[YOUR_FID_A_DIRECTORY]'); along with the path to your script.
 Also, make sure you are in the directory where you want the .RAW files to be produced!
4. My .RAWs are in /data/chamal/projects/lani/MIA_lani/mrs/preprocessing/basis_set_RAWs as well as on ciccs10: ~/.lcmodel/basis-sets/matlabBasis/lc_press_7t_te8p5_300mhz_basis/
5. Edited /data/chamal/projects/eric/erics_mrs_scripts/makebasis.in and saved it: .lcmodel/basis-sets/matlabBasis/lc_press_7t_te8p5_300mhz_basis/lc_makebasis8p5.in
6. Make sure you are logged in to ciccs10 for this part
7. While running lc_makebasis8p5.in, I encountered an error `SEGMENTATION FAULT` even on ciccs10. Gabe reinstalled LCModel to fix the error (it needed to updated since over 2021, the software was abandoned. 
8. Because Gabe reinstalled LCModel and saved the previous installation as .lcmodel.bak, I needed to copy files from the old installation:
mkdir .lcmodel/basis-sets
mkdir .lcmodel/basis-sets/matlabBasis
rsync -avz ~/.lcmodel.bak/basis-sets/matlabBasis/lc* /.lcmodel/basis-sets/matlabBasis/
Running the makebasis.in produced the following error:
At line 277 of file makebasis.f (unit = 1, file = '.lcmodel/basis-sets/matlabBasis/lc_press_7t_te8p5_300mhz_basis/Ala.RAW')
Fortran runtime error: Cannot match namelist object name ala
I found the source of the error. As of 20220221, in the .RAW files produced by FID-A, the $NMID ID and the $FMTDAT are NOT
in quotations, but the ~/.lcmodel/test/raw/*.RAW files have quotations. I went back through and changed my .RAW files.

# Run LCModel
1. After creating the basis set, run LCModel
2. Prepare a run script like the example in: /data/chamal/projects/lani/MIA_lani/mrs/mrs_scripts/RunLCM_mia.sh If you are running the new installation and there is a fatal error resulting from the licensing. Run the following command: touch  $HOME/.lcmodel/license
Then, edit jn_runlcm_7Tpress_8_5ms.sh to include key = 210387309
# After running LCModel, compile all of the CSVs produced with a script like this: /data/chamal/projects/lani/MIA_lani/mrs/mrs_scripts/compileCSV_mia.sh
