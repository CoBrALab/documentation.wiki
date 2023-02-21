# UK Biobank
## Overview
Uk Biobank is a very large dataset of midlife and aging participants acquired in the UK. UK Biobank aims to recruit over 1,000,000 participants. Right now, the dataset contains over 500,000 participants, with 40,000 of them with detailed brain MRI data, and 5,000 with longitudinal MRI data. 

Here is a breakdown of the number of participants per timepoint:
* 1st TP (2006-2010): All participants (500,000+). No MRI data, but lot's of lifestyle and other variables (i.e., could be used to look at midlife risk factors)
* 2nd TP (2012-2013): Only 20,000 participants. No MRI data, few variables available.
* 3rd TP (2014+): Over 40,000 participants with MRI data
* 4th TP (2019+): Over 4,000 participants with MRI data

The age range is between 44 and 85 years old for the 3rd TP, with 80% of the subjects being between 55 and 75 years old. The subjects are mostly healthy, with only a small fraction suffering from dementias and other neurological diseases.

## Non-MRI data

The dataset contains over 20,000 non-MRI variables. There is a very useful [variable browser](https://biobank.ndph.ox.ac.uk/showcase/browse.cgi) to explore the types of variables available. This resource also shows the number of subjects acquired for each variable and each timepoint, as well as details about how the data was acquired (e.g., exact questions asked, screenshots of the questionnaires).

Categories of variables include:
* Sociodemographic
* Lifestyle
* Medical history
* Cognition
* Genetics
* Mental health
* Etc.

Of note, some variables have a lot of missing data, so it would be wise to check if there is enough data in your variables of interest before planning a project! Still, the size of the dataset allows for subsets of the data that are still very large.

## Imaging-Derived Phenotypes
UK Biobank has already processed the brain MRI data with the FSL pipeline, and derived what they call Imaging Derived Phenotypes (IDPs)
These are summary measures of brain morphometry/microstructure/connectivity per structure (e.g., cortial thickness in medial temporal lobe, FA in amygdala, etc.). These numbers are all already available and ready for analysis.

## Raw MRI data
There are 5 types of MRI acquisitions available:
* T1-weighted (T1w)
* Fluid Attenuated Inversion Recovery (FLAIR) (Like a T2w but with nulled CSF signal)
* Diffusion-Weighted Imaging (DWI)
* Susceptibility-Weighted Imaging (SWI)
* Arterial Spin Labelling (ASL) (only for a small subset (1,800) of participants)
* Task and Resting state Functional MRI (fMRI) (Not further discussed here)

### T1-weighted
The T1w images are of good quality (MPRAGE, 1x1x1 mm). These images can be used mainly to investigate the morphology of the brain (i.e., the size and shape of the different brain regions). 


## Resources
* [variable browser](https://biobank.ndph.ox.ac.uk/showcase/browse.cgi)
* [Overview of brain MRI protocol](https://biobank.ndph.ox.ac.uk/showcase/refer.cgi?id=1977)
* [Detailed brain MRI protocol](https://biobank.ndph.ox.ac.uk/showcase/refer.cgi?id=2367)






