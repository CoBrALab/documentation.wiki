# CIC Computing Infrastructure
The CIC computing system consists of 35 Ubuntu Linux workstations and a 10-node Son of Grid Engine compute cluster supported by a redundant shared-login directory service and a nightly-mirrored 200TB redundant NAS storage. All CIC machines present a uniform user and software environment and software quarantine for reproducible scientific computing and processing of imaging data. All popular open source image processing toolkits and pipelines are available and cluster-integrated as well as local workstation based MATLAB processing with a 25 seat site licence.


# Access
The CIC computing systems at this time can only be accessed from within the Douglas University Mental Health Institute. User logins can be obtained by contacting tayna.bardati@douglas.mcgill.ca and gabriel.devenyi@mcgill.ca. Authorized users can access CIC systems remotely via SSH and use SFTP/SCP for data transfer via the hostname ``cicus03``. Windows users can find a suitable client to access systems at http://mobaxterm.mobatek.net/.

MRI data from the human scanner is stored at ``/home/cic/dicoms`` and is available as both DICOM and auto-converted MINC2 format. Data from the scanners is held for 14 days before being removed to make space for new data.

Remote processing is available via access to shared workstations with hostnames ``cicws{01..10}`` in addition to job submission to the cluster for fair-use scheduled processing.

## Documentation
Additional documentation for CIC computing systems is available at
* https://github.com/CobraLab/documentation/wiki/Compute-Cluster-at-the-Douglas-CIC
* https://github.com/CobraLab/documentation/wiki/Managing-jobs-on-SGE-(Sun-Grid-Engine)
* https://github.com/CobraLab/documentation/wiki/Software-Quarantine-at-the-CIC
* https://github.com/CobraLab/documentation/wiki/Running-multiple-MATLAB-cluster-pools-as-a-single-user
* https://github.com/CobraLab/documentation/wiki/Running-interactive-MATLAB-jobs-on-the-cluster
* https://github.com/CobraLab/documentation/wiki/Running-batch-MATLAB-jobs-on-the-cluster