## Parallel Processing Bids Apps in Niagara Compute Canada

Under construction by Eduardo Garza.

First I made the images in my PC using the docker2singularity container. [Instructions are here](http://bids-apps.neuroimaging.io/tutorial/). If we can have the images in the `/projects` folder, then it gets easier.

# Run FMRIprep normally



### Load modules

module load intel/2018.2 openblas/0.2.20 gsl/2.4 gnu-parallel qbatch/git java singularity

Created the joblist file


then:

qbatch -N bids_test --chunksize 1 --walltime=8:00:00 joblist