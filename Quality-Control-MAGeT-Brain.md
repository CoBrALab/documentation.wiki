# Quality Control for MAGeT Brain

After finishing MAGeT Brain, you can produce PNG images of each subject for QC.

* You need several tools in the [MAGeT Docker](https://github.com/CobraLab/MAGeTDocker).

```
$ git clone https://github.com/CobraLab/MAGeTDocker.git
```

MAGeTDocker was intended to be run in a virtualized machine, be sure to fix the path to ``labels_colors.map``
```
#Fix the path to labels_colours.map
$ nano MAGeTDocker/mincmontage
```

* Enter the main folder where you ran MAGeT Brain, create a `QC` folder and run the loop.

```
$ cd MyMagetfolder

$ mkdir QC

$ cp -v ~/MAGeTDocker/labels_colors.map .

$ for file in input/subjects/brains/*.mnc; do /path/to/MAGeTDocker/mincmontage -isostep 1 -slices 16 $file output/fusion/majority_vote/$(basename $file .mnc)_labels.mnc QC/$(basename $file .mnc).png; done

```

* You should be able to see PNG files for each subject. Make sure the labels (in color) match the brain areas you are studying.

Example:

![](http://i65.tinypic.com/wtejhe.png) 
