## Set up
First, after loading to Niagara, load the appropriate modules (or add them to the bash script to submit to the Niagara cluster later on)
```bash
 > module load cobralab
```
## R script
Install the necessary packages 
```R
#!/usr/bin/env Rscript
library(lme4)
library(lmerTest)
library(RMINC)
library(tidyverse)
```
Load your input csv file (file containing the variables in your lmer)
```R
# set working directory 
setwd("/path/to/your/working/directory")

# load data 
data<-read_csv("minclmer_input_file.csv")
```
Run your mincLmer model (see https://rdrr.io/github/Mouse-Imaging-Centre/RMINC/man/mincLmer.html for more info on the specific arguments)

In order to parallelize your jobs on the Niagara cluster, you will have to include the following in your model: ```parallel=c("snowfall", 80)```.  The number you choose corresponds to the number of processors to use in the parallelization. Notice that when you submit a job to the Niagara cluster, you have access to 80 processors per node, so you can set the number of cpus to use to minimally 80. 

An example of mincLmer model should look something like this: 

```R
# run in parallel with multiple processors on the niagara node
vs<-mincLmer(filename ~-1 + time + (time|subject_id), 
            data=data, 
            mask="mask.mnc",
            control=lmerControl(optimizer ="Nelder_Mead"),
            summary_type = "ranef",
            parallel=c("snowfall", 80))

save(vs, file = "minclmer_output.Rdata")
```
If you have to run your model multiple times, I suggest you check the efficiency of your code once it's done running on the cluster by doing ```seff #niagara_job_id``` and check the **CPU and Memory efficiency** so that you can increase the number of processors to be used by R.

Export the desired lmer output in minc files 
```R
unique_id=unique(data['subject_id']) # get the ids in your csv input file 
for(i in 1:nrow(unique_id))
{
  id=unique_id[i,1]
# column of the lmer output you want to extract
  column=paste0("beta-time-subject_id",id) 

# create output directory for each subject
  dir.create(file.path(paste0("output_lmer/",id,"/")), showWarnings = FALSE)

#output file name
  output_minc_file<-paste0("output_lmer/",id,"/",id,"_time-subject_beta_slope.mnc")

# Extract each subject lmer results
  mincWriteVolume(vs,output.filename=output_minc_file,like.filename="commonspace_template.mnc",column = column,clobber=TRUE)
  }

```
## Submit to the Niagara cluster
Once your R script is done, you should now have a bash script to submit it to the Niagara cluster:
```bash
#!/bin/bash
module load cobralab

Rscript name_of_your_mincLmer_script.R
```
And run it (change the time accordingly):
```bash
qbatch -N mincLmer -w 1:00:00 run_minclmer.sh
```
