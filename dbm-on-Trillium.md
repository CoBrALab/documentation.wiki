# wip

## preprocess data
e.g. shiny, new [syntstripN3](https://github.com/CoBrALab/synthstrip_N3)

##
[dbm](https://github.com/CoBrALab/optimized_antsMultivariateTemplateConstruction) requires ants and qbatch. 

## cobralab module
`module load cobralab` will load a stack of software including the perquisites for DBM.  
alternatively you can load the modules separately  

### Alternative method
loading ants on Trillium :
1. module load StdEnv
2. module load ants/2.6.1

install qbatch via [uv](https://github.com/CoBrALab/documentation/wiki/uv-%E2%80%90-python-package-and-project-manager/) 


Make sure qbatch is aware it's on a cluster by exporting QBATCH_SYSTEM

## job_submission_script.sh
```bash
#!/bin/bash

module load cobralab

export QBATCH_PPJ=192
export QBATCH_NODES=1
export QBATCH_SYSTEM="slurm"
export QBATCH_CHUNKSIZE=16


./modelbuild input.csv
```