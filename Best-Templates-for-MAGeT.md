Until there is a simpler solution, this is a good way of finding the best template brains for your sample.

A summary of the steps required:

1. Label ~100-200 possible template brains using the 1st stage in MAGeT brain (simplified or morpho branches). It will do 1_register & 2a_resample labels which are simply atlas-to-template registrations.
2. Make QC images for each atlas to template combination, resulting in ~500 QC images, ~100 per atlas (if you have 100 template brains).
3. Quality control the templates for each atlas registration. 
4. Choose the best atlas to template registrations, and use them as template brains.

Now here it is step by step:

## STEP 1 > Atlas-to-template registrations

Make sure you are in a node `$ gpcdev` and that you have loaded the scinet module `$ module load scinet`. 

Create a new directory wherever you want. Let's call it `best_template`

`mkdir best_template`


Create the MAGeT structure inside the folder `input` as if you were performing [MAGeTbrain](https://github.com/CobraLab/MAGeTbrain) or MAGeTmorph.


This step involves changing the `mb` script structure, therefore, you need to be careful not to change anything else.

Go to your MAGeTbrain directory and inside the folder `bin` you will find the script `mb`. Make sure you decide on either the `simplified` or the `morpho` branch, because the paths are slightly different. I suggest using the `simplified` branch. 

There are many ways to edit the `mb` script, I use `nano`. Write `nano mb` and click `Enter`. Once you are editing the file, click `ctrl + w` to find a text line (2 text lines if you are using the `morpho` branch), and comment them out (add # at the beginning): 

`p.queue.append_commands(STAGE_VOTE, [commandline])` (only simplified)

and 

`p.queue.append_commands(STAGE_MORPHO, [commandline])` (only for morpho)

Example (in `simplified`):

`# p.queue.append_commands(STAGE_VOTE, [commandline])`

Click `ctrl + x` to exit, then you will be asked if you want to save, click `Y` for yes and enter the same name.


Go back to your `best_template` directory and run `$ mb run` as normal. It will take about ~12 hours to run (I haven't checked exactly).


In your `best_template` directory, there will be the `logs` and `output` directories.

## STEP 2 > Create the QC images 

Check inside `output` that you have the folder `registrations` with one folder per atlas (i.e. brain1_t1) and inside one folder per template (subject1, subject2, etc.). Inside each template folder you will find several `xfm` and `mnc` files.

Create the QC images 
