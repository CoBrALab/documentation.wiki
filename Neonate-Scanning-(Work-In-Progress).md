Last updated: 20210507

# Protocol to acquire structural scans from neonate mice

This protocol is heavily based on that from Qiu, L.R., Fernandes, D.J., Szulc-Lerch, K.U. et al. Mouse MRI shows brain areas relatively larger in males emerge before those larger in females. Nat Commun 9, 2615 (2018). https://doi.org/10.1038/s41467-018-04921-2 .

So far, we seek to image pups PND 3-9 (or 10). 

## Before scan
1. Twenty-four hours prior to the first scan, weigh the dam. Inject her with 0.4 mmol/kg dose of MnCl2, prepared in a bicine buffer administered i.p. Formula and dosage information available in CoBrALab drive (title: MnCl2 Neonate) or upon request to Daniel Gallino and Lani Cupo.

## Day of scan
2. Set up the scanner with the correct foam bed from the MRI box, cryocoil, heater, and isoflurane. The pups are too small for the pillow, so it can be left out.

3. Weigh the pup. Induce anaesthesia with 5%, flow rate of ~1.5. Wait ~5 minutes until the pup is anaesthetized. Bring the pup to the scanner. If it is PND3-6 place it as close to the nose cone as possible. If it is PND 7-10, hold it's nose with the nosecone (although not the tooth bar). Tape the pup over it's shoulders, posterior to the brain. Be very careful that for the older pups the chin rest does not strangle them! 

4. Acquire the localizer, wobble, reference power gain, and FLASH. Acquire as many localizers as necessary, but with PV6, ensure that the FLASH is always planned to be scan # 2. For PND 3-6 2% isoflurane is sufficient, but for older pups, isoflurane should be maintained at 3% in our current set up to reduce motion.

5. Remove the pup. If it is the first day of scanning, identify the pup with micro-injections in the paws according to your schema. Ensure that you wipe all blood away before returning the pup to its dam. Regardless of day, rub pup with maternal fecal matter before re-introducing it to the dam. 

## Preprocessing Structural Scans
1. As with adults, convert the scans with brkraw with instructions found [here](https://github.com/CoBrALab/documentation/wiki/bruker2nifti-conversion). 

`for file in ./2021*; do brkraw tonii -s 2 $file; done`

2. We next apply a function to rewerite the niftis, which corrects an issue in the Bruker raw data. The function comes from the ANTs package, so we must load this module, if you haven't loaded it already. The output of this step is individual images with _fix.nii.gz appended to their names. 

```
module load ANTs
for file in *nii.gz; do
  ConvertImage 3 ${file} $(basename $file .nii.gz)_fix.nii.gz
done
```

3. QC the structural scans, as you would with adult scans (for a starting place, look [here](https://github.com/CoBrALab/documentation/wiki/Mouse-QC-Manual-(Structural))).

4. Convert to mincs for the preprocessing:
`for file in ./*fix.nii.gz; do nii2mnc $file $(basename ${file%.nii.gz}.mnc); done`

5. make a folder per timepoint: 
#Here, even if you scanned on P09, call it P10, because I think it needs correspondence with directory names of the models we have from Lily Qiu's work. 
mkdir p03/ p05/ p07/ p10/

6. move images to corresponding folders in the form: 
`for file in *03_1-2*.mnc; do mv $file p03; done`

7. copy over the  model images from the Qiu paper to use in the preprocessing script. They can be found: /data/chamal/projects/lani/neonate/preproc_v3_test/models/Pydpiper-pride-of-models 

8. Next, run the preprocessing. We use a version of the script that Gabe edited for the neonates from Lani's project, but right now (20230303) it has not yet been centralized the way the other preprocessing scripts have been. This document must be edited when it has been incorporated. 
a. module load minc-toolkit ANTs
b. Copy the preprocessing script to your folder from:  /data/chamal/projects/lani/neonate/scripts/neonate_preprocessing_v3_lc.sh
c. Make a little script to run the preprocessing:
`nano run_neonate_preproc.sh`
In this script write:

```
for dir in .; do
  for file in ${dir}/*mnc; do
    mkdir -p preproc3_output/$(basename $(dirname $file))
    #to run the script, change echo in the next line to bash
    echo neonate_preprocessing_v3_lc.sh ${file} $(basename $(dirname $file)) preproc3_output/$(basename $(dirname ${file}))/$(basename $file)
  done
done
```
In this script, dir is each of the directories (p03, p05, etc.). file is each of the mincs. The variable: $(basename $(dirname $file)) should be something like "P03" which tells the script which age-appropriate model to use. The output is found in preproc3_output with the same directory structure. For each input image, you will have four outputs: the original minc, the mask.mnc the lsq6.mnc and the lsq6_mask.mnc. The primary output of interest to check will be the lsq6.mnc. 

Trouble-shooting: if you're running into any errors, first check all of the paths to the models, data, and output and make sure they are what you expect. 

8. Look at each of the lsq6.mnc images to make sure they are cleaned as expected (for example, not half cropped-out). 

You have now finished preprocessing. 

## Running DBM on longitudinal structural scans from neonates

The major difference between the adult DBM and the neonatal DBM is that for the neonates we must extract the brains before running the DBM. That is because there is such drastic change from PND 3 to 9/10, especially in the cerebellum, that the registration will fail in these regions, as seen in the top row of the figure below:
![cupo_committee_3](https://user-images.githubusercontent.com/43609456/222816461-e84760fa-a95b-4126-a681-b0b970120282.png)
If we extract the brains, the hard boundary of brain:outside of brain aids registration and allows us to successfully register across timepoints, as seen in the image in the bottom right of the figure above. Here I will explain how to extract the brains. 

