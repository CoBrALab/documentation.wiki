# wip

## preprocess data
e.g. shiny, new [syntstripN3](https://github.com/CoBrALab/synthstrip_N3)

##
[dbm](https://github.com/CoBrALab/optimized_antsMultivariateTemplateConstruction) requires ants and qbatch both of which are available as part of the cobralab module

## cobralab module
`module load cobralab` will load a stack of software including the perquisites for DBM.  

## Sample job_submission_script.sh
```bash
#!/bin/bash

module load cobralab

export QBATCH_PPJ=192
export QBATCH_NODES=1
export QBATCH_SYSTEM="slurm"
export QBATCH_CHUNKSIZE=32


./modelbuild input.csv
```