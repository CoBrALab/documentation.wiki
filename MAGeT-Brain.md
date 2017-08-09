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

## MAGeT Brain (simplified branch)

The difference between the `simplified` and `morpho` branches is that the first one only performs the segmentation and volumetric pipeline, whereas the `morpho` performs segmentation, volumetric and morphology analysis. You cannot mix the analyses, therefore if you only want segmentation and volumetric analysis use `simplified`, but if you will do `morpho` on a later stage, then do everything in the `morpho` branch. Also remember that at the moment `morpho` is only available for the following structures: thalamus, globus pallidus, striatum and hippocampus. If you wish to perform the `morpho` pipeline, read this tutorial first and then follow this tutorial (https://github.com/CobraLab/documentation/wiki/MAGeT-Morph).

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

Remember to activate the MAGeTbrain software so you can use it:
```
> source MAGeTbrain/bin/activate
```

### Load the appropriate software
The only module you need is `scinet`, it will automatically load all the others needed.

``> module load scinet``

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
The inputs at the atlas level consist of an atlas brain, as well as a corresponding label or segmentation file for each atlas brain.  These serve as the starting point for MAGeTbrain.  CobraLab provides atlases for subcortical structures (striatum, thalamus, gp), hippocampus subfields, amygdala and cerebellum ([https://github.com/CobraLab/atlases](https://github.com/CobraLab/atlases)).  You may clone a copy of the atlases repository to your home folder, so that you have a copy of the labels for yourself. Or, if you are in Scinet copy them from '/project/m/mchakrav/atlases' 

The atlas brains live on scinet, as they are too large to store on github.  It is important to note that the labels for subcortical structures (thal, gp, striatum) are painted on one brain, while hyppocampus, amygdala and cerebellum labels are painted on a different set of 5 atlas brains. Make sure you use the correct `brain` `label` combination.  

For subcortical labels, you require the atlas brain:
```
/project/m/mchakrav/atlases_from_git/T1/colin27_t1_tal_lin.mnc
```
For hippocampus, amygdala or cerebellum, you require the five atlas brains in:
```
/project/m/mchakrav/atlases_from_git/T1/brain*mnc
```

Copy the appropriate atlas brains into your `input/atlases/brains/` folder.  For subcortical, this would be done using the following command:
```
> cp /project/m/mchakrav/atlases_from_git/T1/colin27_t1_tal_lin.mnc input/atlases/brains
> ls input/atlases/brains
colin27_t1_tal_lin.mnc
```
For hippocampus, amygdala or cerebellum, you would instead do the following:
```
> cp /project/m/mchakrav/atlases_from_git/T1/brain*.mnc input/atlases/brains
> ls input/atlases/brains
brain1.mnc  brain2.mnc  brain3.mnc  brain4.mnc  brain5.mnc
```

In similar fashion, copy the required labels into the `input/atlases/labels` folder.  It is important to note that at this point, you can only run one label set at a time.  For example, you can have a folder called `maget_subcort` and another called `maget_hippoamyg`, separated from each other.  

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

It is important to select the correct label set for your application.  For subcortical segmentation with the colin27 atlas, you can find the label set for the striatum, thalamus and pallidum at
```
/project/m/mchakrav/atlases_from_git/colin27-subcortical/labels/thalamus-globus_pallidus-striatum.mnc
```

For running MAGeTbrain with the 5brain atlas set, you may select labels from one of the following:

Hippocampus Subfields and White Matter:```/project/m/mchakrav/atlases_from_git/hippocampus-whitematter/labels/*mnc```


Hippocampus Subfields:```/project/m/mchakrav/atlases_from_git/hippocampus-subfields/labels/*mnc```


Cerebellum:```/project/m/mchakrav/atlases_from_git/cerebellum/labels/*mnc```


Amygdala:```/project/m/mchakrav/atlases_from_git/amygdala/labels/*mnc```

Users interested in hippocampus subfield segmentation are recommended to use the Hippocampus Subfields and White Matter label set, which includes both the hippocampus subfields and white matter structures (alveus, fimbria, fornix, mamillary).  Appropriate references and legends (i.e. which label value corresponds to which structure) can be found on the CobraLab github at https://github.com/CobraLab/atlases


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

The first thing you need to do is to check if there are outputs. Sometimes you will get warnings or errors but the outputs are correct. All the labels that are completed will be in the `/output/fusion/majority_vote` folder.  First, make sure you have the correct number of labels respective to the subject brains using the `ls|wc` (list to pipe wordcount) command.  If you notice that a few did not go through the pipeline, it may be because that subject crashed during voting.  If this happens just re-run the pipeline.  MAGeT Brain will not overwrite any of the correctly and successfully completed files.  It will understand where it left off and will run the brains that failed. 

As a note, if you want to include more subjects at a later stage, you just input them in `input/subjects/brains` and `mb run` again. It will only process the new ones.

You can check to see if there are any errors in the log files:

Please open and read all logfiles for indications of errors, common problems include:

 - "Out of memory aka OOM
 - Running out of disk space either due to your account or the group be at it's limit
 - Running out of walltime, check the Resources vs. Limits line at the end of the file.

Bottom line is that before asking for help, be sure to fully read log files to find possible issues.

Once you have all the labels, make a folder named `labels` in your main folder and copy the labels there:

`$ cp -v output/fusion/majority_vote/* labels/`

There are two methods:

1. The [Automatized Image Method](https://github.com/CobraLab/documentation/wiki/Quality-Control-MAGeT-Brain).

or

2. The long but more precise:

Check each subject's brain against each label. You can do this by downloading the data where you can use Register or Display, then check each one.

`$ Display -gray input/subjects/brains/subject1.mnc -label labels/subject1_labels.mnc`

or 

`$ register input/subjects/brains/subject1.mnc labels/subject1_labels.mnc`

### Volume extraction

Now that you have all the labels you can extract the volumes and carry on with your analyses.  To extract the volumes of your label files you can use the label_vols script that is in your original MAGeT brain folder you downloaded.  This should be located here:

`$ label_vols labels/*`

or

`$ label_vols output/fusion/majority_vote/*`

This will only print out on screen all of the corresponding volumes.  Ideally you want the volumetric data in a format readable by Excel, R, or SPSS. For this you do:

`$ label_vols labels/* > output.csv` 

Note that the first line indicates the label number.  The user must already know what label number is associated to which structure (you can check the atlas README or the atlas page in here). 
In the CSV file, each row corresponds to a subject and each column to a label. The cells contain the volume data in mm3.