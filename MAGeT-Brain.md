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

## A note on atlases and symbolic links

MAGeTBrain has a known bug which requires atlases to be physically present in the input folder rather than linked to another location. Although it's a nice space-saver to use symbolic links to point to atlases in their original location, you must actually copy the /brains and /labels folders for MAGeT to run correctly. 

## Configuring your bashrc