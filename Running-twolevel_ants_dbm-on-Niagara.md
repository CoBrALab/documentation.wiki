The twolevel_ants_dbm pipeline is a longitudinal or cross sectional pipeline to produce unbiased deformation based morphometry outputs, suitable for voxelwise analysis. Full details of the pipeline is available at https://github.com/CobraLab/twolevel_ants_dbm

This document will only cover the specifics of running this pipeline on Niagara, exact configuration of the pipeline itself is left to the reader to decide on based on the documentation for the pipeline itself.

The main difference compared to the default configuration of the pipeline is that the cluster integration is inappropriately configured to talk to Niagara. A modified version of ``antsMulivariateTemplateConstruction2.sh`` must be used, which integrates job submission via qbatch.

In order to use this pipeline on Niagara, run this one time:
```
> module load anaconda3
> pip --user install tqdm pathos
```

When running the pipeline, load appropriate modules:
```
> module load intel/2018.2 openblas/0.2.20 gsl/2.4 minc-toolkit/1.9.16 minc-toolkit-extras/1.9.16 gnu-parallel qbatch/2.1 ANTs/20180814 anaconda3
```

Finally, after determining the configuration of interest based on https://github.com/CobraLab/twolevel_ants_dbm, add
```
--modelbuild-command ${QUARNTINE_PATH}/twolevel_dbm/niagara-antsMulivariateTemplateConstruction2.sh
```