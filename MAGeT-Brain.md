-----UNDER CONSTRUCTION-----

This page contains instructions for setting up and running the Multiple Automatically Generated Templates (MAGeT) brain segmentation algorithm.  Given a set of labelled MR images (atlases) and unlabelled images (subjects), MAGeT produces a segmentation for each subject using a multi-atlas voting procedure based on a template library made up of images from the subject set.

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

## Configuring your bashrc

In your home folder, there is a 'hidden' file called bashrc.  This file contains configuration information for scinet, and it is run each time you log in.  In your bashrc, you can instruct scinet to load certain software packages automatically each time you log in.  

We need to edit the bashrc so that your account is appropriately configured with the necessary software.  If this is your first time on scinet, it is suggested that you copy paste the text below into your bashrc, deleting what was previously there.  If you have used scinet before, please email Raihaan at `patelraihaan@gmail.com`.  Depending on your previous usage, as well as your comfort level with modules and software, various levels of adjustment may be required and this is better handled on a case by case basis.

```
if [ -f /etc/bashrc ]; then
       . /etc/bashrc
fi

# commands which work for both GPC and TCS can go here

module load /project/m/mchakrav/quarantine/modules/quarantine
module load gnu-parallel
module load gcc
module load nano
module load intel
module load extras
module load python

export PATH=$PATH:/scinet/gpc/bin/

HOST=$(uname)

if [ "${HOST}" == "AIX" ]; then
        # do things for the TCS machine
        # user environment for all shells goes here
        # replace colon with your own commands
        :
else
        # do things for the GPC machine

        #module load intel openmpi

        # user environment for all shells goes here
        # replace colon with your own commands
        :
fi

MCHAKRAV_HOME=/home/t/tpaus/mchakrav
PIPITONE_HOME=/home/m/mchakrav/pipitone
MCHAKRAV_SCRATCH=/scratch/t/tpaus/mchakrav
PIPITONE_SCRATCH=/scratch/m/mchakrav/pipitone

module load /project/m/mchakrav/quarantine/modules/minc-tools/mice-chihiro
module load use.own

alias ls="ls --color"
```

To edit your bashrc, you can use `vi` or another editor of your choice.  Make sure you are in your home folder, where the bashrc is located. `vi` is a screen-oriented text editor originally created for the Unix operating system.  To start `vi` simply type:
```
> cd
> vi .bashrc
```
This will open up your bashrc using vi.  To exit type:
```
> :q
```
This will close vi and lead you back to the terminal.

Now open up your bashrc with vi and edit it such that all the pathways and modules are correct.  To do this type:

`vi` has two modes "command mode" and "insert mode".  Naturally when opening a document with `vi` you will be in "command mode".  This does not allow for typing/editing in the file.  To make changes you must switch to "insert mode".  Type "i".  Now you are in "insert mode" and can now write/make changes to your file.  After adding everything that you wanted press the "Esc" key to get out of "insert" mode and into "command mode".  Now type ":w" to save changes to your file.  Finally, as before, type ":q" to exit `vi`. `cat` your .bashrc file to quickly check if the changes you made are there.

```
> vi .bashrc
#Enter insert mode, make changes, go back to command mode, save and quit
> cat .bashrc

if [ -f /etc/bashrc ]; then
       . /etc/bashrc
fi

# commands which work for both GPC and TCS can go here

module load /project/m/mchakrav/quarantine/modules/quarantine
module load gnu-parallel
module load gcc
module load nano
module load intel
module load extras
module load python

export PATH=$PATH:/scinet/gpc/bin/

HOST=$(uname)

if [ "${HOST}" == "AIX" ]; then
        # do things for the TCS machine
        # user environment for all shells goes here
        # replace colon with your own commands
        :
else
        # do things for the GPC machine

        #module load intel openmpi

        # user environment for all shells goes here
        # replace colon with your own commands
        :
fi

MCHAKRAV_HOME=/home/t/tpaus/mchakrav
PIPITONE_HOME=/home/m/mchakrav/pipitone
MCHAKRAV_SCRATCH=/scratch/t/tpaus/mchakrav
PIPITONE_SCRATCH=/scratch/m/mchakrav/pipitone

module load /project/m/mchakrav/quarantine/modules/minc-tools/mice-chihiro
module load use.own

alias ls="ls --color"
```

In order for these changes to take effect you must log out of the node and log back onto it.  Log out of the gpc node, and you will find yourself on the login node.  Log back into the gpc, if there is a problem with your bashrc you will receive an error message.  If not, you made your changes correctly.

```
> logout
Connection to gpc02 closed.
> gpcdev
ssh  gpc01
Last login: Tue Jan 27 17:27:20 2015 from scinet01
```

# How to Run MAGeTbrain

Now that your bashrc is setup, you may begin setting up your run of MAGeTbrain.  This will include cloning the MAGeTbrain repository, setting up and populating your input folder, choosing the appropriate branch of MAGeTbrain and running the pipeline.

## Cloning (downloading) MAGeTbrain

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
MAGeTbrain has different branches, or different versions, each with different functions.  When you initially clone MAGeTbrain though, you only have one branch - the 'simplified' branch which is the default branch.  This version of MAGeTbrain will produce a segmentation for each of your input images, which you can visualize and use to obtain volume measurements.  

As of February 4th, 2015, our shiny new morphology branch is also available.  In addition to segmentations and volumes, this branch of MAGeTbrain also produces morphology outputs such as 3D surfaces and displacements for each input image.  This branch is functional, and will in time become the default as it also provides the standard volume output.  For the time being however, if you wish to run the morphology branch we ask that you check out it out separately from simplified.  

If you are running simplified, you may skip ahead to the next section.  If you are looking for morphology analysis, you will need to use a combination of the following commands which navigate in and out of the git branches.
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
You have now checked out the morphology branch, mb_morpho_tmp.  If you run MAGeTbrain with this branch checked out, you are running the morphology pipeline.  If you wish to run the simplified branch, you must check that branch out.  If you were to log out now, you would still have the morphology branch checked out when you log back in, it will not reset.  If you ever need to check what branch you are on, you can use `git status`.  Below is an example of using the git commands to navigate.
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

## Load the appropriate software
The next step is to load the required software modules, and add the `MAGeTbrain/bin` folder to your path.  You can use the 'module avail' command to see which module are available to you, 'module list' to see which modules you have loaded, and `module load MODULE` to load modules.  Use the `module avail` command, you should expect to see a large number of modules being listed, and the end of the output text should look similar to below:
```
> module avail
...
...
------------------------/project/m/mchakrav/quarantine/modules ------------------------------
CIVET/1.1.10            FSL/5.0.7               minc-tools/mice-chihiro quarantine
CIVET/1.1.12            minc-toolkit/1.0.01     python/2.7.8
```
If the above modules are not available to you, it is likely that your bashrc needs to be edited.  Contact `patelraihaan@gmail.com`.  

MAGeTbrain requires the `minc-tools/mice-chihiro` module.  Load it, and list your modules to confirm it is loaded.
```
> module load minc-tools/mice-chihiro
> module list
Currently Loaded Modulefiles:
  1) quarantine                     4) nano/2.2.4                     7) python/2.7.2                  10) gotoblas/1.13-singlethreaded
  2) gnu-parallel/20140622          5) intel/12.1.3                   8) use.own                       11) openmpi/1.4.4-intel-v12.1
  3) gcc/4.6.1                      6) extras/64_6.4                  9) gnuplot/4.6.1                 12) minc-tools/mice-chihiro
```
You now have access to the `minc-tools`.  Next, add the MAGeTbrain folder to your path so that you can easily use the MAGeTbrain commands.
```
> source MAGeTbrain/bin/activate
```

## Setting up your input folder
Now it is time to set up your input folder.  Your project folder, along with your data, should live in your `scratch` folder on scinet.  `scratch` has much more space than your home folder.  However, `scratch` is purged every three months by scinet.  Any data that is untouched for three months will be deleted at that point, be sure to save your data elsewhere (note that your home folder on scinet is not the place to save data long term either, you will have to download it to your local machine).

Go into your `scratch` folder and create a folder for your current project.  Name your folder something relevant to your project. 
```
> cd
> ls
MAGeTbrain  scratch
> cd scratch
> mkdir maget_example
> cd maget_example/
> ls

``` 

MAGeTbrain has a command to instantly setup your input folder structure, `mb init`.  After using this command, you should have a newly created folder within your project folder called input.  You may explore your input folder to fine the `atlases`, `templates, and `subjects` subdirectories.  Morphology users should also have a `model` subfolder.
```
> mb init
> ls
input
> ls input
atlases model subjects templates
```

## Populating your input folder
The next step is to populate each of the subdirectories in your input directory.

### Subjects




## A note on atlases and symbolic links

MAGeTBrain requires atlases to be physically present in the input folder rather than linked to another location. Although it's a nice space-saver to use symbolic links to point to atlases in their original location, you must actually copy the /brains and /labels folders for MAGeT to run correctly. 