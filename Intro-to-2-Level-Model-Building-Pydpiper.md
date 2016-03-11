So you want to run 2 level model building version of pydpiper?

Why: You have MRI scans and want to know if there are volume differences between groups (e.g. stimulated animals vs not, or mutant vs not), AND you have a longitudinal design with multiple scans per subject over time.

Note: This volumetric assay is deformation based (it stretches and fits your brain images to an average and asks HOW MUCH stretching or shrinking was needed to make a single scan overlap with said average). It gives you an estimate of this for every voxel (a jacobian) which you can then test statistically at every voxel. Then you can map these statistics back onto the average to see where groups are different and in what way (bigger or smaller). If you want raw volumes, MAGeT brain is probably a better idea.

The following example deals with a longitudinal mouse experiment done at the CIC.

#Running

1) Make a directory for your run.

2) Make a csv file in this directory with a list of all the ABSOLUTE PATHS of scans you want to include. E.g. /data/chamal/projects/dan/scans/mincs/subject1scan1.mnc

a) The first column contains paths to each scan at the first timepoint, the second column for the second timepoint, etc.

b) Each row is assumed to be a different subject. Subjects must have at least two timepoints or the pipeline will fail. 

c) Don't put in headers at the top of the columns, don't put subject number in the rows. Only paths.

3) Make a script for the run in the directory. Here is an example:

    module load anaconda/2.3
    module load minc-toolkit/1.9.10
    module load pyminc/0.41
    module load minc-stuffs
    module load pydpiper/1.15

    twolevel_model_building.py --verbose --pipeline-name=20160217acuablong \
    --num-executors 80 \
    --lsq6-simple \
    --init-model /opt/quarantine/resources/DorrSteadmanUllmann/MBM_100um/Dorr_2008_Steadman_2013_Ullmann_2013_on_NRXN1a_v1.mnc \
    --lsq12-subject-matter mousebrain \
    mnclist.csv

a) "twolevel_model_building.py" is the program that runs the pipeline

b) Type "twolevel_model_building.py --help" to get options for the command.

c) "verbose" means the terminal will talk to you as the cluster crunches through the steps of the pipeline.

c) Name your pipeline. This one is called "20160217acuablong".

d) You must specific the number of executors (processing units) to use.

e) The lsq6 stage involves the initial major alignment by rotation. This script used "simple", which means the scans can be assumed to be in the same general orientation and native space as your initial model or atlas. This is generally NOT a safe assumption unless you've done some fancy preprocessing to your images and atlas. Most users should use "--lsq6-large-rotations" which tests a large amount of orientations before settling on a best fit.

f) The "init-model" is where you tell the script which atlas to use. Do so!

g) The finer adjustments in lsq12 must be told if they are trying to fit a human or mouse brain.

h) Finally, you must point the script at the csv you previously made with all the absolute paths to scans listed.

4) Run your script. In the mean time you can ponder, why am I running this script? What do I hope to accomplish? Am I happy with the choices I've made? Why am I here? What is existence? And so on. The point is, you'll have a lot of time.

#Quality Control

So your terminal seems to be accepting commands again, so your pipeline run finished... or did it? How can you tell? Did it do a good job? QC'ing is a must before moving on to look at your results. Your results are meaningless if the process failed at some point.

1) Inside the folder where you conducted your 2-level run, there should now be a few more folders. You'll notice a first level folder (where each subject's different timepoints were registered together) and a second level folder (where each subject's average was then itself registered to other subjects in one final big average). There are also a ton of logs, notably a pipeline.log which you can open in a text editor if you're the kind of person who can make sense of that. For everyone else who's not a computer or Gabe, move to step 2.

2) Load the "minc-tools" module. To get a visual idea of each registration, use the following for-loop to make .png's for quality control for first level registrations. This was lifted directly from https://wiki.mouseimaging.ca/display/MICePub/twolevel_model_building

    # set scale to 1 for human data, and to 20 for mouse data
    scale=20;
    for nlindir in *_firstlevel/*_nlin;
      do topleveldir=`dirname $nlindir`;
      subjectbase=`basename $nlindir _nlin`;
      for subj in ${topleveldir}/${subjectbase}_processed/*/resampled/*final-nlin.mnc;
        do subjbase=`basename $subj .mnc`;
        mincpik -clobber -scale $scale  --triplanar $subj /tmp/${subjectbase}_sample_${subjbase}.png;
      done;
      mincpik -clobber  -scale $scale   --triplanar ${nlindir}/*nlin-3.mnc /tmp/${subjectbase}_avg.png;
      montage -geometry +2+2 /tmp/${subjectbase}_avg.png /tmp/${subjectbase}_sample_*png ${topleveldir}/${subjectbase}_QC.png;
    done

Now look at those .png's with

    eog  *_firstlevel/*_QC.png

What you'll see is each subject pop up one at a time. Three slices at different orientations for each scan appear. So if subject 1 has 3 timepoints, three scans (with 3 orientations each) show up plus the final average (also 3 orientations). The average is the one on the bottom right. Check to make sure the orientations and sizes are similar and in the same place. Press right arrow key to move to the next subject's scans and average. If you have 17 subjects for instance, you will have 17 of these to go through.

3) Now it's time to QC the second level registrations. Create the image with

    for secondlevelnlin in *_secondlevel/*_nlin;
      do secondleveltopdir=`dirname $secondlevelnlin`;
      for subjavg in ${secondleveltopdir}/second_level_processed/*/resampled/*final-nlin.mnc;
        do subjavgbase=`basename $subjavg .mnc`;
        mincpik -clobber -scale $scale  --triplanar $subjavg /tmp/second_level_sample_${subjavgbase}.png;
      done
      mincpik -clobber -scale $scale  --triplanar *_secondlevel/*_nlin/*nlin-3.mnc /tmp/second_level_avg.png;
      montage -geometry +2+2 /tmp/second_level_avg.png /tmp/second_level_sample_*.png ${secondleveltopdir}/secondlevel_QC.png
    done

And summon the image with

    eog *_secondlevel/*_QC.png

Again, check if everything is roughly the same size and orientation, with a pretty average. There should be one image this time as all subject's averages are present and registered to a final one. As such, the number of mnc's shown here is subject number + 1.

#Looking at Results

Great so everything worked out honky dory, but where do your results live? How do you make fancy brain maps to impress the boss? WHAT DOES IT ALL MEAN?

1) As always, make a folder to run your analysis in.

2) Make a csv with your subjects, whatever information you might want to include in your model (timepoint will be present because 2 level model building is longitudinal, then sex, genotype etc) and whatever jacobians you're interested in.

a) For R to do statistics on your csv, its easiest to put all these categories into their own labelled columns. Try to avoid special characters in your column headers. Underscores are fine though. So have subject number in one column, sex in another, etc.

![](http://s27.postimg.org/d0o6rfvg3/Screenshot_from_2016_03_11_13_45_54.png)

b) When it comes to scan timepoint however, you'll have multiples. R likes to have one row per scan, so the csv shown above simply runs through all the subjects for timepoint 1, then repeats all subjects (and all their other info) for timepoint 2 and then again for timepoint 3. R doesn't mind redundancy and doesn't care if subject 1a is listed as female 3 separate times or just once. We organize things this way so that every scan can have an associated jacobian (deformation value) file listed with it.

c) The csv should contain columns with the jacobians you're interested in, listed as absolute paths. So where do you find them? You're probably interested in the deformations needed to match each scan to the final average, so in your analysis folder for running the 2 level model building, check the "pipelinename_firstlevel" folder. Inside are a series of folders with different steps of registration for all of your subjects.

Note: These folders are named after your first timepoint scan names, but don't be fooled, info for all of your scanning timepoints is contained within each!

Inside each of the "whatever_processed" folders here are folders for each timepoint for that subject. Inside each of those folders is a stats-volumes folder for that one scan. Inside this finially is where your Jacobians live. But there are many.

Absolute Jacobians tell you how much overall deformation was necessary, taking into account major brain size differences. It ignores the major linear-scaling steps. So if one mouse had a huge brain compared to the rest, it's deformations are going to be massive. This can obscure more subtle effects, so you're likely going to want to look at...

Relative Jacobians have the overall brain size pre-accounted for because they use the major linear scaling steps. here, your one massive mouse brain will not stand out. instead, relative Jacobians 