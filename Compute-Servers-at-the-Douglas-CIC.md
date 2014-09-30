In addition to the workstations available at the CIC, we also provide a large compute cluster, consisting of 10 compute servers with 24 CPUs and 48 GiB of RAM. These compute servers are intended to be used for long running processing jobs. The compute nodes are managed by a scheduling system (SGE/OGE) in order to distribute the load across the machines, and to provide fair access to the machines.

In order to use these compute servers, users must develop their analysis pipelines into a form where they can be run without intervention. The pipeline should also be broken up into as many small independent steps as possible in order to take advantage of the many CPUs available in the compute cluster. The exact process by which this is done will vary based on the tools you are using to process your data. If you need help, see your friendly neighbourhood Research Computing Associate for advice.

Once you have your pipeline arranged in such a way that it can be run without intervention, you will then need to decide how to submit the analysis job to the compute cluster.

### Single Job Submission
Submitting a single job to the compute cluster is handled via the `qsub` command:

```
> qsub -V -j yes -cwd -b ./mypipeline -- <mypipeline arguments here>
Your job nnnn ("mypipeline") has been submitted
```

