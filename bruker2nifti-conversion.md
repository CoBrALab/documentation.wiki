Please just `module load brkraw` to use the latest version

Best practice as of now is using brkraw for both structural and functional scans. https://brkraw.github.io/ 

### Access file information

Then you can read information about your files as follows:<br/>

```brkraw info 20201202_MCH_NEO_DEV_003.5q1/```


### Convert from bruker to nifti (BIDS format)

This is the recommended approach for all studies.

Brkraw can help you automatically format all your niftis into the standardized BIDS format. This is convenient for running RABIES, as RABIES requires your data to be in BIDS. Otherwise, it is also good practice to use BIDS.

First generate a BIDS datasheet (.xlsx):<br/>

```brkraw bids_helper <input directory with your bruker files> <name of xlsx file>```

In that file you will find a column for the filename of each scan (RawData), the id for each subject (SubjID), the session or timepoint for that scan (SessID), and the scan number (ScanID) and its type of scan (DataType). An example of this is shown in the next figure: 

![Screenshot 2024-02-09 at 3 48 36 PM](https://github.com/CoBrALab/documentation/assets/65029012/1526debb-1871-4ac5-8f88-bc8aa234dece)


You may wish to modify the spreadsheet. For example, you can change the SubjID from '1' to 'KET001' if that fits better with your naming scheme. You should double check the 'DataType' column to make sure that each scan is properly classified as 'anat', 'func' or 'fmap' (aka fieldmap - applies to B0 and B1 maps), since bids_helper is prone to making mistakes in that column. It is also recommended to add the sequence type in the 'acq' column (e.g. EPI, FLASH, RARE etc.) as well as the modality in the 'modality' column (e.g. bold, T1w, T2w etc). If you have functional data, add the task to the 'task' column (e.g. rest). Also, if data is longitudinal, 'sesID' number should be changed to fit the correct session number. Finally, if you have multiple copies of the same sequence type ('acq') for the same subject and session, you will need to either: a) delete the rows corresponding to unnecessary scans (i.e. if one didn't turn out good so you had to reacquire it), or b) if you wish to use both, you need to specify a unique run number in the 'run' column (e.g. the first scan is run 1 and the second scan is run 2).

Now you can convert your scans using:<br/>

```brkraw bids_convert <path to bruker scans> <path to xlsx file> -o <path to directory for converted scans>```


More information on BIDS here: https://bids.neuroimaging.io/getting_started/index.html

### Convert from bruker to nifti using 'brkraw tonii' (Quick and dirty way)

Only use this approach if you want to convert one subject or one scan quickly to check the output. The newer version of BRKRAW will generate parentheses in the output file name, so this function is not recommended for use on an entire dataset.

You can convert all scans in one folder as follows:<br/>

```brkraw tonii 20201202_MCH_NEO_DEV_003.5q1/```

If you know your FLASH is the 4th scan, for example, and only want to convert that, you can do as follows:<br/>

```brkraw tonii 20201202_MCH_NEO_DEV_003.5q1/ -s 4```
