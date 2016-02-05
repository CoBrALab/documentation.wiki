Until there is a simpler solution, this is a good way of finding the best template brains for your sample.

A summary of the steps required:

1. Label ~100-200 possible template brains using the 1st stage in MAGeT brain (simplified or morpho branches). It will do 1_register & 2a_resample labels which are simply atlas-to-template registrations.
2. Make QC images for each atlas to template combination, resulting in ~500 QC images, ~100 per atlas (if you have 100 template brains).
3. Quality control the templates for each atlas registration. 
4. Choose the best atlas to template registrations, and use them as template brains.

Now here is step by step:

STEP 1

Create a new directory wherever you want. Let's call it `best_template`

`mkdir best_template`

STEP 2

Create the MAGeT structure inside the folder `input` as if you were performing [MAGeTbrain](https://github.com/CobraLab/MAGeTbrain) or MAGeTmorph.


