Your rat data may need preprocessing, therefore here are the preprocessing steps performed by the script mentioned here:

* flip
* reorder dimensions to standard "RMINC" mouse ordering
* center
* N4 bias field correct everything
* Otsu mask
* re-bias field correct with otsu mask

First, have your rat brains in MINC.

![MINC](https://i.imgur.com/McceRHe.png)

## Preprocessing

Use the tool build by Gabriel (rat-preprocessing.sh) at the end of this page.

### NIAGARA instructions.

Load the modules:

`module load intel/2018.2 openblas/0.2.20 gsl/2.4 minc-toolkit/1.9.16 python/3.6.4-anaconda5.1.0 minc-stuffs/0.1.21^minc-toolkit-1.9.16 mouse-thickness/0.1.1^minc-toolkit-1.9.16 gnu-parallel qbatch/git minc-toolkit-extras/1.9.16`

The ways to use the script are either by file:

`rat-preprocessing.sh input output`

Example: `rat-preprocessing.sh rat1_t1.mnc rat1_t1_preproc.mnc`

Or, process in parallel.

`for i in data/minc/*/*; do file=$(basename $i); echo rat-preprocessing.sh ${i} preproc/${file%.*}_pp.mnc; done > ratpreproc`

`qbatch -N fatrat_preproc --chunksize 1 --walltime=12:00:00 ratpreproc`

Check the preprocessed files and that's it.

![PREPROC](https://i.imgur.com/Dljs39d.png)
