After finishing MAGeT Brain, you can produce PNG/JPG images of each subject for QC. A script is available from [minc-toolkit-extras](https://github.com/CobraLab/minc-toolkit-extras) or `module load minc-toolkit-extras`

From here, the format of the command is:
```
$ MAGeT-QC.sh <input subject file> <input label file> <output qc image>
```

Example:
```
$ MAGeT-QC.sh input/subjects/brains/subject1_t1.n4correct.cutneckapplyautocrop.lsq6.mnc output/fusion/majority_vote/subject1_t1.n4correct.cutneckapplyautocrop.lsq6_labels.mnc QC/subject1_t1.n4correct.cutneckapplyautocrop.lsq6.jpg
```

And the result:
![82007000_t1 n4correct cutneckapplyautocrop beastextract lsq6_labels](https://user-images.githubusercontent.com/3001850/56828492-6d6b2200-682f-11e9-9374-4e85c3a77277.jpg)