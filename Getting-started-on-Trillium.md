## Getting started

Sign up for a Digital Research Alliance of Canada account.  

Trillium access requires opting-in. In your CCDB account _Resources -> Access Systems -> Trillium -> I request access_.  

You'll need to set up [Multifactor Authentication](https://docs.alliancecan.ca/wiki/Multifactor_authentication).  

Give the [Trillium Quickstart](https://docs.alliancecan.ca/wiki/Trillium_Quickstart) a read.

On first login make sure to run 
```bash
trisetup
```

Then run this
```bash
ln -sf /project/rrg-mchakrav-ab/gdevenyi/quarantine/cobralab-bashrc ~/.bashrc
```

**You must logout and login for this to take effect.**

## Software

### CoBrALab

`module load cobralab` will load most software you need.

Note: you may see this, this is fine to ignore

`Lmod Warning: `
`-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------`
`The following dependent module(s) are not currently loaded: java/21.0.1 (required by: nextflow/25.04.6)`
`-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------`




### Access to scratch and project

You will find your scratch and project directories at `~/links/projects` and `~/links/scratch`


### Trillium modules
Documentation on using modules provided by Compute Canada on the Trillium cluster is available [here](https://docs.alliancecan.ca/wiki/Trillium_Quickstart#Software).

If you're looking for something specific, try `module spider <name>`

### Python
Documentation is available on using `uv` to manage python software (available in cobralab module). See [here](https://github.com/CoBrALab/documentation/wiki/uv-%E2%80%90-python-package-and-project-manager).

### Deformation Based Morphometry
Documentation for running DBM on Trillium is [here](https://github.com/CoBrALab/documentation/wiki/dbm-on-Trillium).