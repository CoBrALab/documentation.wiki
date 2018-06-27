Running large statistical models in R on your local machine can take a very long time. In order to speed up the process, you can break up your jobs and send them to the cluster. 

First you will need to load the following modules:
```R
module load R/3.4.0
module load rstudio
module load R-extras/3.4.0
module load minc-toolkit/1.9.16
module load RMINC/1.5.1.0^minc-toolkit-1.9.16^R-3.4.0
```

Now you can launch your `rstudio` session.

After loading in the libraries you'll need to do work, running the following lines will allow you to submit your jobs to the cluster:
```R
options(RMINC_BATCH_CONF="/opt/quarantine/RMINC/1.5.1.0^minc-toolkit-1.9.16^R-3.4.0/install/RMINC/parallel/sge_batchtools.R")
default.resources <-
  list(nodes = 1,
       cores = 2,
       walltime = "01:00:00")
```
In order to parallelize your jobs and send them to the cluster, you will have to include the following in your model: `parallel=c("sge",200)`. The number you choose corresponds to how many jobs you are chunking your model into. An exmaple model will look something like this:

```R
mincLmer(abs_jac ~ ns(age,1)*new_groups+(1|mouse_id),filtered.data, mask=votedmask, parallel=c("sge",100))
```