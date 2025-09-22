# WIP

## Getting started

Sign up for a Digital Research Alliance of Canada account.  
Trillium access requires opting-in. In your CCDB account _Resources -> Access Systems -> Trillium -> I request access_.  
You'll need to set up [Multifactor Authentication](https://docs.alliancecan.ca/wiki/Multifactor_authentication).  
Give the [Trillium Quickstart](https://docs.alliancecan.ca/wiki/Trillium_Quickstart) a read.

On first login make sure to run 
```bash
trisetup
```
Then run the two commands
```bash
chown :def-mchakrav-ab -R $SCRATCH && chmod g+rX -R $SCRATCH && chmod g+s $SCRATCH
```

## Software
### Trillium modules
Documentation on using modules provided by Compute Canada on the Trillium cluster is available [here](https://docs.alliancecan.ca/wiki/Trillium_Quickstart#Software).

### Python
Documentation is available on using `uv` to manage python software. See [here](https://github.com/CoBrALab/documentation/wiki/uv-%E2%80%90-python-package-and-project-manager).

### Deformation Based Morphometry
Documentation for running DBM on Trillium is [here](https://github.com/CoBrALab/documentation/wiki/dbm-on-Trillium).