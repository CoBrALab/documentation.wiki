do this all with an example from Steph's data

## Input / Creating a .mnc Tag File from a Single Coordinate
-- describe how to enter paxinos coordinates into x/y/z in Elisa's file using register \
-- create a .tag file \
-- load into Display and convert into .mnc 

## Algorithm 
-- May need to dilate .mnc tag file from above 2-3 times for it to work with ANTs \
-- run Gabe's code, use mincmorph dilate at the end 

## Output
-- should be a single binary voxel \
-- confirm by registering with Allen template (the way Yohan created it) \
-- may need to dilate before resampling to a different resolution / before finding an overlapping allen tracer
