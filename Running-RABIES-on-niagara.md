First log in on to compute canada and install the singularity image:
```bash
singularity build rabies.sif docker://gabdesgreg/rabies:tag
```
The "tag" should be one of the available versions on docker hub https://hub.docker.com/r/gabdesgreg/rabies/tags .
Then you can run the singularity container to execute RABIES by calling the newly created singularity image rabies.sif. Refer to RABIES documentation for further details on containers: https://github.com/CoBrALab/RABIES
<br/>

The next step is to create a script which will execute rabies as a job on the compute niagara clusters.
You use the following syntax to write a script (e.g. rabies_singularity_call.sh):

```bash
#!/bin/bash
#SBATCH --time=24:00:00
#SBATCH --nodes=1
#SBATCH --account=rrg-mchakrav-ab
module load singularity
singularity run -B /home/m/mchakrav/lanicupo/scratch/20201023_RABIES/nii_inputs:/nii_inputs:ro \
-B /home/m/mchakrav/lanicupo/scratch/20201023_RABIES/rabies_out:/rabies_out \
/home/m/mchakrav/lanicupo/scratch/20201023_RABIES/rabies.sif -p MultiProc preprocess /nii_inputs /rabies_out \
--disable_anat_preproc \
--anatomical_resampling 0.15x0.15x0.15 \
--autoreg


```

The "-p MultiProc" will activate the option to run the pipeline using the multiple cores available on niagara clusters (80 cores per node, so up to 80 parallel processes). The option #SBATCH --nodes=1 will specify the number of nodes to request.
You can display the --help message by simply typing "singularity run /path_to_singularity_image/rabies-0.2.0.sif --help", to prepare your RABIES call.
<br/>

You might want to execute the newly created .sh script by calling "bash rabies_singularity_call.sh" and making sure there is no errors in the syntax of the command. To send the job request on the clusters: "sbatch rabies_singularity_call.sh". You can then visualize your job list through "squeue -u your_account_name"
