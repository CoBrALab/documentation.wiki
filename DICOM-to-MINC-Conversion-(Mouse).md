So you've got some scans from the Bruker 7T magnet here at the CIC and want to use our animal imaging tools on them. Unfortunately, most of our tools work with mnc format; a format that the Bruker computer cannot generate itself. Ideally, your operator has exported the raw scans at least as DICOM format, which can now be converted into mnc. This wiki explains how to do that conversion.

It is good practice to make separate copies of your raw data in a different conversion/preprocessing directory before beginning. Don’t work with the only copies of scans you have as you may lose/alter them irreversibly.

This new flow replaces the old derp (Dan’s elegant and rapid preprocessing) script. Conversion to minc and the rest of the preprocessing are now separate tools. This page is only for conversion to DICOM, see "Mouse Scan Preprocessing" for the rest of the preprocessing steps.

#dcm2mnc

Most of our tools require scans to be in .mnc format to be useable. DICOM versions of scans can be exported from the acquisition computer (but not mincs directly), and then converted easily into mincs by using the “dcm2mnc” command. It requires the modules minc-toolkit and minc-toolkit-extras pre-loaded.

    >dcm2mnc   [options]   <input_files directory>   <output_files directory>

For example:

    >dcm2mnc -usecoordinates ./* .

...would take all recognizable DICOMs from your working directory and make mnc copies in the same directory. Note that the mincs will all be inside their own new folder. It is suggested to collect your mnc files in one place and name them sensibly at this point.

Example script with module loading and cleanup features:

/data/chamal/projects/dan/bin/dcm2mnc