# Multiple Automatically Generated Templates (MAGeT) brain segmentation algorithm

MAGeT analysis changes very fast due to everyday improvements, we will try to have this tutorial up-to-date. Here is the link to the toolbox: [https://github.com/CobraLab/MAGeTbrain](https://github.com/CobraLab/MAGeTbrain)

Given a set of labelled MR images (atlases) and unlabelled images (subjects), MAGeT produces a segmentation for each subject using a multi-atlas voting procedure based on a template library made up of images from the subject set.

It is recommended to read over this entire document before going through any of the steps so that you have a high level understanding of the steps involved.

MAGeT brain is configured to run on SciNet, a super computing cluster.  To run MAGeT brain you will need a SciNet account.
  

## Logging in and Setting up your SciNet Account

Access SciNet from the command line, using the SSH command.  You will need to know your SciNet username and password.  
```
> ssh USERNAME@login.scinet.utoronto.ca
USERNAME@login.scinet.utoronto.ca's password:
```
You will be asked to type in your password.  Note that as you type, the letters will NOT appear.  This is a security feature, don't let it throw you off!

After logging in, you will find yourself on a login node.  This is a gateway to computing cluster, and is not where you will be doing work and running programs.  While on the login node, you should see something like this:
```
scinet01-ib0-$
```
Once you access the General Purpose Cluster (GPC), which is where you will be running programs, you will see something like this:
```
gpc-f102n084-ib0-$
```
While you are on the login node, access the GPC:
```
> gpcdev
ssh  gpc02 
Last login: Fri Jan 16 17:07:10 2015 from scinet01
```
If this does not work, you can use the `ssh` command:
```
> ssh gpc01
Last login: Fri Jan 16 12:13:05 2015 from scinet01
```
There are four main clusters (01, 02, 03, 04) which you can choose from.  When using `gpcdev` it is chosen at random, if you `ssh` you may choose any of the four - it will not make a difference to your work.

After logging in, you should find yourself in your home directory, located at `/home/m/mchakrav/USERNAME`.  Use the `pwd` command to confirm this.  On SciNet, you can have a `home` folder and a `scratch` folder.  The `scratch` folder is where you will be doing most of your work as it provides much more storage than `home`.  If you keep uploading MR images to your `home`, you will find yourself exceeding your disk quota.  You can `cd` into your `scratch` folder as well, located at `/scratch/m/mchakrav/USERNAME`.  You can use the `ls` command to list the contents of the directory you are in, after your first log in you will find that both your `home` and `scratch` are empty.
```
> pwd
/home/m/mchakrav/USERNAME
> ls 
> cd /scratch/m/mchakrav/USERNAME
>ls
```
As you will be travelling between your `home` and `scratch` folders often, it is useful to create a symbolic link to your `scratch` folder from your `home` folder.  Go back to your `home` directory to do this.  A useful trick - when going back to your home directory you can simply type
`cd` instead of `cd /home/m/mchakrav/USERNAME`.
```
> cd
> ln -s /scratch/m/mchakrav/USERNAME/ scratch
> ls
scratch
```
You can now travel directly to your `scratch` folder from your home folder.
```
> cd
> pwd
/home/m/mchakrav/USERNAME
> cd scratch/
> ls
> pwd
/home/m/mchakrav/USERNAME/scratch
```

Make sure you have a copy of the .bashrc in your home. `cp -v /project/m/mchakrav/bashrc-template ~/.bashrc`


## MAGeT Brain (simplified branch)

The difference between the `simplified` and `morpho` branches is that the first one only performs the segmentation and volumetric pipeline, whereas the `morpho` performs segmentation, volumetric and morphology analysis. You cannot mix the analyses, therefore if you only want segmentation and volumetric analysis use `simplified`, but if you will do `morpho` on a later stage, then do everything in the `morpho` branch. Also remember that at the moment `morpho` is only available for the following structures: thalamus, globus pallidus, striatum and hippocampus.

### Cloning (downloading) MAGeTbrain

MAGeTbrain is housed in a repository on github.  To get a copy of MAGeTbrain, you must clone it from the repository, using the `git clone` command as well as the link on the right hand side of the MAGeTbrain home page (https://github.com/CobraLab/MAGeTbrain).  You may clone the repository anywhere you like, although doing so in your home folder is a logical choice.  After cloning, you will see some messages printed to the screen.  Use `ls` to see your newly created MAGeTbrain folder

```
> cd 
> git clone https://github.com/CobraLab/MAGeTbrain.git  
Initialized empty Git repository in /home/m/mchakrav/patelmo6/MAGeTbrain/.git/
remote: Counting objects: 1430, done.
remote: Compressing objects: 100% (48/48), done.
remote: Total 1430 (delta 33), reused 0 (delta 0)
Receiving objects: 100% (1430/1430), 746.53 KiB, done.
Resolving deltas: 100% (872/872), done.
> ls
MAGeTbrain  scratch
```

## Checking out the right branch
MAGeTbrain has different branches, or different versions, each with different functions.  When you initially clone MAGeTbrain though, you only have one branch - the 'simplified' branch which is the default branch.  This version of MAGeTbrain will produce a segmentation for each of your input images, which you can visualize and use to obtain volume measurements. The morphology pipeline is explained more ahead.   

Remember to export the MAGeTbrain path in the bashrc file so you can use it.
Edit the `.bashrc` using `nano` as such `$ nano ~/.bashrc`


Your .bashrc should have this line at the end:

`export PATH=$HOME/MAGeTbrain/bin:$HOME/bin/:$PATH`


### Load the appropriate software
The only module you need is `scinet`, it will automatically load all the others needed.

`$ module load scinet`

### Setting up your input folder

Now it is time to set up your input folder.  Your project folder, along with your data, should live in your `scratch` folder on scinet.  `scratch` has much more space than your home folder.  However, `scratch` is purged every three months by scinet.  Any data that is untouched for three months will be deleted at that point, be sure to save your data elsewhere (note that your home folder on scinet is not the place to save data long term either, you will have to download it to your local machine).

Go into your `scratch` folder and create a folder for your current project.  Name your folder something relevant to your project. You need one folder for each atlas, here we will use the Colin atlas (thalamus, globus pallidus and striatum).

```
> cd
> ls
MAGeTbrain  scratch
> cd scratch
> mkdir magetb_colin
> cd magetb_colin/
> ls

``` 

MAGeTbrain has a command to instantly setup your input folder structure, `mb init`.  After using this command, you should have a newly created folder within your project folder called input.  You may explore your input folder to fine the `atlases`, `templates`, and `subjects` subdirectories.  Morphology users should also have a `model` subfolder.
```
> mb init
> ls
input
> ls input
atlases model subjects templates
```

### Populating your input folder
The next step is to populate each of the subdirectories in your input directory.

(MAGeTBrain requires atlases to be physically present in the input folder rather than linked to another location. Although it's a nice space-saver to use symbolic links to point to atlases in their original location, you must actually copy the files directly for MAGeT to run correctly.  The same applies for the subjects and templates.)

### Subjects
In your input folder, you will find a `subjects/brains` folder, which is where your subjects will be stored.  You can upload images using the `rsync` command.  This must be done **from your local machine**.
```
rsync -avz $filestoupload username@login.scinet.utoronto.ca:/path/on/scinet/to/upload/to
```
For example, on my local machine I could upload to my `subjects/brains` folder using the following command:
```
rsync -avz *mnc patelmo6@login.scinet.utoronto.ca:/home/m/mchakrav/patelmo6/scratch/maget_example/input/subjects/brains/
```

### Templates
Your templates folder should be populated with 21 images from your subject set.  It is important to note that these 21 images should be found in both your `templates` folder AND your `subjects` folder.  A common error is to remove them from the `subjects` folder, and then wonder why there are no segmentations for them at the end of the pipeline.  You should have copy in both the `templates` and `subjects` folders.

Your 21 templates should be chosen as a demographically representative set of your subject set.  Choose a representative number of patients and controls, and try to achieve a similar gender and age spread as well. You could also use the alternative method mentioned [here](https://github.com/CobraLab/documentation/wiki/Best-Templates-for-MAGeT).

### Atlases 
The inputs at the atlas level consist of an atlas brain, as well as a corresponding label or segmentation file for each atlas brain.  These serve as the starting point for MAGeTbrain.  CobraLab provides atlases for subcortical structures (striatum, thalamus, gp), hippocampus subfields, amygdala and cerebellum ([https://github.com/CobraLab/atlases](https://github.com/CobraLab/atlases)).  You may clone a copy of the atlases repository to your home folder, so that you have a copy of the labels for yourself.  

The atlas brains live on scinet, as they are too large to store on github.  It is important to note that the labels for subcortical structures (thal, gp, striatum) are painted on one brain, while hyppocampus, amygdala and cerebellum labels are painted on a different set of 5 atlas brains. Make sure you use the correct `brain` `label` combination.  

For subcortical labels, you require the atlas brain:
```
/home/m/mchakrav/patelmo6/models/colin27-subcortical/brains/colin27_t1_tal_lin.mnc
```
For hippocampus, amygdala or cerebellum, you require the five atlas brains in:
```
/home/m/mchakrav/patelmo6/models/brains/*mnc
```

Copy the appropriate atlas brains into your `input/atlases/brains/` folder.  For subcortical, this would be done using the following command:
```
> cp /home/m/mchakrav/patelmo6/models/colin27-subcortical/brains/colin27_t1_tal_lin.mnc input/atlases/brains
> ls input/atlases/brains
colin27_t1_tal_lin.mnc
```
For hippocampus, amygdala or cerebellum, you would instead do the following:
```
> cp /home/m/mchakrav/patelmo6/models/brains/*mnc input/atlases/brains
> ls input/atlases/brains
brain1.mnc  brain2.mnc  brain3.mnc  brain4.mnc  brain5.mnc
```

In similar fashion, copy the required labels into the `input/atlases/labels` folder.  It is important to note that at this point, you can only run one label set at a time.  If I want both hippocampus and amygdala segmentations, MAGeTbrain's current configuration will not allow me to place labels from both of those label sets into my input folder. 
I would have to do one run with hippocampus labels, and a separate run with amygdala labels, meaning they need to be a whole other folder and process from the beginning. For example, you can have a folder called `maget_subcort` and another called `maget_hippo`, separated from each other.  

Further to this point, MAGeTbrain expects a certain naming convention between your atlas brains and labels.  If I have an atlas brain titled `brain1.mnc`, in `input/atlases/brains`, I must have a `brain1_labels.mnc` in `input/atlases/labels`.  

The following would be incorrect:
```
> ls input/atlases/brains
colin27_t1_tal_lin.mnc
> ls input/atlases/labels
colin27_t1_tal_lin_subcortical.mnc
```
as would:
```
> ls input/atlases/brains
brain1.mnc  brain2.mnc  brain3.mnc  brain4.mnc  brain5.mnc
> ls input/atlases/labels
brain1_labels.mnc  brain2_labels.mnc  brain3_labels.mnc  5_labels.mnc
```

The correct convention for the two examples above would be:
```
> ls input/atlases/brains
colin27_t1_tal_lin.mnc
> ls input/atlases/labels
colin27_t1_tal_lin_labels.mnc
```
and
```
> ls input/atlases/brains
brain1.mnc  brain2.mnc  brain3.mnc  brain4.mnc  brain5.mnc
> ls input/atlases/labels
brain1_labels.mnc  brain2_labels.mnc  brain3_labels.mnc  brain4_labels.mnc  brain5_labels.mnc
```

### Running MAGeTbrain
Now that your model, atlases, templates and subjects folders have been populated, you are ready to run MAGeTbrain.  In addition to the `mb init` command you have already used, there are 3 more MAGeT commands to learn: `mb status`, `mb check` and `mb run`.  `mb check` looks through your input folder, and confirms you are set up correctly and your naming conventions are correct.  If `mb check` returns nothing, that means you have no errors in your set up.  `mb status` gives you an update on how many commands are still required to run.
```
> ls
input
> mb check
> mb status 
1 models, 5 atlases, 1 templates, 1 subjects found
2 preprocessing of images commands left
5 atlas-to-template registration commands left
2 template-to-subject registration commands left
5 transform merging commands left
5 label propagation commands left
1 label fusion commands left
```

To run the MAGeTbrain pipeline, use `mb run` for the simplified branch. 

Simply `$ mb run`

After that, expect to see a large list of commands printed to the screen.  This is the pipeline spitting out all the commands it needs to run.  You should also be able to see it submitting scripts to the scinet scheduler.

### Check the Output

Check that the jobs are being run in the cluster.

`$ qstat -a |less` [this allows you to see your jobs - press q to exit]

To see all the jobs on Scinet:

`$ showq -r` [shows all scinet running jobs]
`$ showq -i` [shows all scinet jobs in que]
`$ showq -b` [shows all scinet blocked jobs]

After your jobs have completed, you should now have two addiitonal folders where you did `mb run` (in addition to your initial input folder):

`$ ls`
`input`  `logs`  `output`

Check to see if there are any errors in the log files:

While in your /home/m/mchakrav/YOURUSERNAME/scratch/YOURPROJECTNAME directory do:

`$ grep -i error logs/*`  [is to check which of the log files have error listed in them]
`$ grep -il error logs/*` [lists the files themselves that have error listed in them]

All the labels that are completed will be in the `/output/fusion/majority_vote` folder.  First, make sure you have the correct number of labels respective to the subject brains using the `ls|wc` (list to pipe wordcount) command.  If you notice that a few did not go through the pipeline, it may be because that subject crashed during voting.  If this happens just re-run the pipeline.  MAGeT Brain will not overwrite any of the correctly and successfully completed files.  It will understand where it left off and will run the brains that failed. 

As a note, if you want to include more subjects at a later stage, you just input them in `input/subjects/brains` and `mb run` again. It will only process the new ones.

### Quality Control

Once you have all the labels, make a folder named `labels` in your main folder and copy the labels there:

`$ cp -v output/fusion/majority_vote/* labels/`

For the time being, the only way to do proper quality control is to check each subject's brain against each label. You can do this by downloading the data where you can use Register or Display, then check each one.

`$ Display -gray input/subjects/brains/subject1.mnc -label labels/subject1_labels.mnc`

or 

`$ register input/subjects/brains/subject1.mnc labels/subject1_labels.mnc`

### Volume extraction

Now that you have all the labels you can extract the volumes and carry on with your analyses.  To extract the volumes of your label files you can use the label_vols script that is in your original MAGeT brain folder you downloaded.  This should be located here:

`$ label_vols *`

This will only print out on screen all of the corresponding volumes.  Ideally you want the volumetric data in a format readable by Excel, R, or SPSS. For this you do:

`$ label_vols * > output.csv` 

Note that the first line indicates the label number.  The user must already know what label number is associated to which structure (you can check the atlas README or the atlas page in here). 
In the CSV file, each row corresponds to a subject and each column to a label. The cells contain the volume data in mm3.


## MAGeT Morph (mb_morpho_tmp branch)

In addition to segmentations and volumes, this branch of MAGeTbrain also produces morphology outputs (variables) such as 3D surfaces and displacements for each input image.  This branch is functional, and will in time become the default as it also provides the standard volume output.  For the time being however, if you wish to run the morphology branch we ask that you check out it out separately from simplified.  Note that at this time, morphology is available for subcortical stuctures (striatum, thalamus, gp) and hippocampus.  

You will need to use a combination of the following commands which navigate in and out of the git branches.

```
> git status #shows which branch you are currently on
> git branch #shows which branches are available to you
> git checkout #allows you to switch from branch to branch
```
Go into you MAGeTbrain folder.  Use `git branch -a` to view a complete list of existing branches.  Those branches prefixed with 'remotes' are those that exist, but you are not currently tracking.  You should see a `remotes/origin/mb_morpho_tmp`, which is the branch you want to get your hands on.  Checkout a copy of it using `git checkout -t`.

```
> cd MAGeTbrain/
> ls
CITATION  README.md  bin  doc
> git branch
* simplified
> git branch -a
* simplified
  remotes/origin/32gnode
  remotes/origin/64gnode
  remotes/origin/HEAD -> origin/simplified
  remotes/origin/bash
  remotes/origin/breakup
  remotes/origin/devel
  remotes/origin/fix-scriptname
  remotes/origin/master
  remotes/origin/mb_morpho_origin
  remotes/origin/mb_morpho_tmp
  remotes/origin/morpho
  remotes/origin/simplified
  remotes/origin/workdir-control
> git checkout -t remotes/origin/mb_morpho_tmp
Branch mb_morpho_tmp set up to track remote branch mb_morpho_tmp from origin.
Switched to a new branch 'mb_morpho_tmp'
```
You have now checked out the morphology branch, `mb_morpho_tmp`.  If you run MAGeTbrain with this branch checked out, you are running the morphology pipeline.  If you wish to run the simplified branch, you must check that branch out.  If you were to log out now, you would still have the morphology branch checked out when you log back in, it will not reset.  If you ever need to check what branch you are on, you can use `git status`.  Below is an example of using the git commands to navigate.

```
> git status
# On branch mb_morpho_tmp
nothing to commit (working directory clean)
> git branch
* mb_morpho_tmp
  simplified
> git checkout simplified
Switched to branch 'simplified'
> git status
# On branch simplified
nothing to commit (working directory clean)
> git checkout mb_morpho_tmp
Switched to branch 'mb_morpho_tmp'
> git status
# On branch mb_morpho_tmp
nothing to commit (working directory clean)
```

### Load the appropriate software
The only module you need is `scinet`, it will automatically load all the others needed.

`$ module load scinet`

### Setting up your input folder

This is done the same as for the `simplified` branch. In fact, all of the input folder files are exactly the same, except, that you include a folder called `model`. I will avoid repeating the same steps as in the `simplified` branch, so just make sure you follow the steps and come back here. Just make sure you use: `mb init`, check the folders (with the `model` folder added as well) and populate the folders.

 ### Model
This input only applies to the morphology pipeline.  The model provides a common space in which to investigate morphological displacements.  The surface objects also live at the model level.  Similar to atlases, there is one model for subcortical structures and another for hippocampus/amygdala/cerebellum.  MAGeTbrain expects input transforms as well, which are calculated transforms from the model to the atlas or atlases.

For convenience, pipeline ready model folders have already been set up under `/home/m/mchakrav/patelmo6/models/morpho_models`.  There, you will find one folder for subcortical runs, and another for hippocampus, amygdala or cerebellum runs.  Depending on your structures of interest, copy the appropriate .mnc file to your `input/model/brains` folder, the appropriate objects to your `input/model/objects` folder, and the appropriate transforms to your `input/model/xfms` folder. Importantly, the file or files inside `brains` have to match the name of the files in the `xfms` folder with a `to_` prefix (i.e. `brains/brain1.mnc` | `xfms/to_brain1.xfm`).  For example, if I am interested in the hippocampus, I would do the following:
```
> cp /home/m/mchakrav/patelmo6/models/morpho_models/hc_amyg_cerebellum/model/brains/model.mnc input/model/brains
> cp /home/m/mchakrav/patelmo6/models/morpho_models/hc_amyg_cerebellum/model/objects_hc/*obj input/model/objects
> cp /home/m/mchakrav/patelmo6/models/morpho_models/hc_amyg_cerebellum/model/xfms/* input/model/xfms
```

Example of the input folders' files for the Colin brain (thalamus, globus pallidus, striatum):

```
input/

-atlases/
--brains/
---colin27_t1_tal_lin_tgps.mnc
--labels/
---colin27_t1_tal_lin_tgps_labels.mnc  

-model/
--brains/
---colin27_t1_tal_lin_tgps.mnc
--objects/
---gp_left.obj  gp_right.obj  striatum_left.obj  striatum_right.obj  thalamus_left.obj  thalamus_right.obj
--xfms/
---to_colin27_t1_tal_lin_tgps.xfm
 
-subjects
--brains/
---*.mnc 

-templates/
--brains/
---*.mnc (21 brains)
```

### Running MAGeTmoprh

In the same way as with the `simplified` branch, you need to use `mb check` and `mb status`. 

Example with with `hippocampus`, one subject and one template:

```
> mb status --surfaces --voronoi
1 models, 5 atlases, 1 templates, 1 subjects found
2 preprocessing of images commands left
5 atlas-to-template registration commands left
2 template-to-subject registration commands left
5 transform merging commands left
5 label propagation commands left
1 label fusion commands left
10 model to subj transform merging commands left
5 subject grid commands left
1 grid average calculation commands left
12 model object displacement calculation commands left
60 model to subject object transformation commands left
12 median surface calculations commands left
12 recompute normals for median surface commands left
12 calculate voronoi commands left
12 calculate voronoi sa commands left
12 surface blurring commands left
```

To run the MAGeTmoprh use `mb run --surfaces --voronoi`.  After either of those commands, expect to see a large list of commands printed to the screen.  This is the pipeline spitting out all the commands it needs to run.  You should also be able to see it submitting scripts to the scinet scheduler.

```
> mb run --surfaces --voronoi
1 models, 5 atlases, 1 templates, 1 subjects found
running 2 commands after stage NONE*
DBG: MOD mb: LINE 578: exec: qbatch -N mb_imageprep_2015-02-04T18-19-24 --afterok_pattern NONE* - 24 4:00:00
	subj_prep....
...
...
Submitting .scripts/mb_imageprep_2015-02-04T18-19-24_0 (jobid: 27094694.gpc-sched-ib0)
...
...
	/home/m/mchakrav/patelmo6/MAGeTbrain-dev/bin/mb run morpho -s subject1 --surfaces --voronoi -q parallel
Submitting .scripts/mb_morph_2015-02-04T18-19-24_0 (jobid: 27094698.gpc-sched-ib0)
```

### Check the Output

The output is checked in the same way as in the `simplified` branch, except for the modelspace, gridavg and displacement now included.

```
project_folder/
    output/
      modelspace/     - subject images registered (lsq9) to the model image
      registrations/  - XFM files (e.g. from pairwise registrations)
      gridavg/        - averaged grid transform for each subject, as <subject>_grid.mnc
      displacement/   - .txt vertex displacement files for each subject, as <subject>_<obj>.txt
```

### Quality Control

For checking the labels, use the same QC as in `simplified`. For the `morpho` QC, you can use `brain-view2`.

First, check the models:

```
cd ~/SUBCORT_MODELS_Oct282011

brain-view2 striatum_left_rot.obj striatum_right_rot.obj
```

Models also exist for the thalamus and the gp (globus pallidus)

Then, to visualize an individual's morphmetry data we can also use brain-view2:

```
cd ~/MRI/MAGeT_morph/Eduardopp_ap_015_t1

brain-view2 ~/SUBCORT_MODELS_Oct282011/striatum_left_rot.obj Eduardopp_ap_015_t1_striatum_left_dp.txt
```

This shows the dot product after any residual linear components are removed (this is the one you should use for analysis):

```
brain-view2 ~/SUBCORT_MODELS_Oct282011/striatum_left_rot.obj Eduardopp_ap_015_t1_striatum_left_nl_only_dp.txt
```

This shows only local surface area changes (use the 5 mm or 3 mm blur files):

```
brain-view2 ~/SUBCORT_MODELS_Oct282011/striatum_left_rot.obj Eduardopp_ap_015_t1_striatum_left_vorn_SA_5mm_blur.txt
```

### Analysis

Your variables of interest are in the TXT files in the `output/displacement` folder. Those variables are `displacement` and `surface area`. The analysis is done in the same fashion as CIVET cortical thickness analysis.

First start R in the directory that contains all of the MAGeTmorph outputs. Remember from here on, the commands are in R:

```
R
```

(As an insider's tip, I prefer to use Rstudio because it let's me see the command line and the database at the same time).

Then in the R terminal load the RMINC library:

```
library(RMINC)
```

To do analysis we need to read in a data file (make sure you have one subject per row, and one variable per column):

```
gf <- read.csv('Absolutepitch_Ed2.csv')
```

Do a quick check that you read the file in directory:

```
names(gf)

summary(gf)
```

Access the contents of a column using '$' eg:
```
gf$ID
```

Create a new column with all of the file names within it (and paths). RMINC needs the paths to each subject TXT file:

```
gf$left_thalamus_morph <- paste("/home/egarza/MRI/MAGeT_morph/Eduardopp_", gf$ID,"_t1/Eduardopp_", gf$ID, "_t1_thalamus_left_dp.txt", sep="")
```

Now check to see that you did this correctly.

In R print the new column:

```
gf$left_thalamus_morph
```

Then check for the existance of at least one of the files:

```
ls /home/egarza/MRI/MAGeT_morph/Eduardopp_c_035_t1/Eduardopp_c_035_t1_thalamus_left_dp.txt
```

So now its time for stats!!! Yeah!

Use vertexLm for the GLM analysis (if you don't know what GLM or ANOVA is, you shouldn't be doing this alone). In this example, I'm doing the `displacement` as my dependent variable and group as the independent dichotic variable. The other variables are my covariates:

```
vs <- vertexLm(left_thalamus_morph ~ group + age + gender, gf)
```

Now check for significance after multiple comparisons:

```
vertexFDR(vs)
```

The output tells you if anything survives FDR correction. My interest column here is `group`. In this example, there is a significant difference between groups. Each line represents an alpha, use the one you chose (usually 0.05):

```
FDR Thresholds:
 	F-statistic (Intercept) group age gender
0.01     	NaN     	NaN   NaN NaN	NaN
0.05     	NaN     	3.5433  NaN NaN	NaN
0.1      	NaN     	NaN   NaN NaN	NaN
0.15     	NaN     	NaN   NaN NaN	NaN
0.2      	NaN	2.327472   NaN NaN	NaN
```

If you get anything significant, output the vertex-wise t-stats so you can visualize them with `brain-view2`:

```
 write.table(vs, file='AP_processors_thalamus_left.txt',col.names=F, row.names=F)
```

Visualize stats:

```
$ brain-view2 thalamus_left_rot.obj Eduardopp_c_035_t1_thalamus_left_dp.txt
```

The VS file contains the columns of what the results mean in brain-view2:

```
Columns:  
0 F-statistic
1 R-squared
2 beta-(Intercept)
3 beta-sexM
4 beta-age
5 t-value-(intercept)
6 t-value-group
7 tvalue-age
```
In `brain-view2`, choose the appropriate column (in my case 6+1 because brain-view2 does not have 0) and threshold it to the significant T value after FDR correction (i.e. t= 3.54). 

Remember that mallar is lazy. Mallar has coded the stats such that -ve t vals mean outward displacement and +ve tvals mean inward displacement.