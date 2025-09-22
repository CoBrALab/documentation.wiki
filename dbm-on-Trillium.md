# wip

## preprocess data
e.g. shiny, new [syntstripN3](https://github.com/CoBrALab/synthstrip_N3)

##
[dbm](https://github.com/CoBrALab/optimized_antsMultivariateTemplateConstruction) requires ants and qbatch. 

loading ants on Trillium :
1. module load StdEnv
2. module load ants/2.6.1

install qbatch via [uv](https://github.com/CoBrALab/documentation/wiki/uv-%E2%80%90-python-package-and-project-manager/)

Make sure qbatch is aware it's on a cluster by exporting QBATCH_SYSTEM

## job_submission_script.sh
```bash
#!/bin/bash

module load StdEnv/2023
module load ants/2.6.1
source .venv/bin/activate

export QBATCH_PPJ=192
export QBATCH_NODES=1
export QBATCH_SYSTEM="slurm"
export QBATCH_CHUNKSIZE=16


./modelbuild input.csv
```