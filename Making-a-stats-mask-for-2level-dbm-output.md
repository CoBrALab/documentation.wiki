This page covers the basics of creating a stats mask for the 2level dbm outputs obtained after following this wiki: https://github.com/CoBrALab/documentation/wiki/Running-twolevel_ants_dbm-on-Niagara for this pipeline: https://github.com/cobralab/twolevel_ants_dbm

These steps cannot be completed on Niagara, so do them on the CIC. 

You may have noticed in your outputs from the twolevel_ants_dbm that the mask provided is an otsu mask, not appropriate for use in your model. Here we will walk through the process of registering a mask to the template produced by your dbm. As an example, I will be using mouse brains, but the procedure is the same for humans.

What you need:
1. a model average, such as the DSURQE_40micron_average, henceforth referred to as "model"
2. a mask associated with the model, such as the DSURQE_40micron_mask, henceforth referred to as "mask"
3. the template produced from your dbm run, which can be found within your run directory at ./output/secondlevel/secondlevel_template0.nii.gz henceforth referred to as "template"

All files must be niftis.

module load minc-toolkit

Step 1: Register your model to your template.
Here is the command:

`antsRegistrationSyN.sh -d 3 -f <template> -m <model> -o model_to_template -j 1 -p f`

`-d 3` signifies the images are 3 dimensional

`-f` means your template is the fixed image

`-m` means your model is the moving image

--Bonus mini-lesson: In my case, the model is much higher resolution than my template (40microns vs 70microns). By using the lower resolution image as the fixed image, we are conserving computation time, which should be fine for a mask. In theory you could also reverse the fixed and model images and then apply the inverse of the transform in Step 2, but for simplicity and to avoid waste, we will do it this way.--

`-o` means the outputs will have the prefix "model_to_template"

`-j` means the registration will use histogram matching

`-p` means the precision will be a float

Step 2: Apply the transformations garnered from Step 1 to the mask so it is fits the template
Command:

`antsApplyTransforms -d 3 -i <mask> -o mask_on_template.nii -t model_to_template1Warp.nii.gz -t model_to_template0GenericAffine.mat -n GenericLabel --verbose -r <template>`

`-d` signifies the images are 3 dimensional

`-i` is the input mask

`-o` is the name of the output file, which will be the mask on the template.

`-t` are your transform files

`-n` the interpolator used will be Generic Label, which is the best interpolator for discrete data (added by the venerable Gabriel A. Devenyi) 

`--verbose` provides terminal outputs

`-r` is your reference image.

Once you have run both of these you can use convert the output, mask_on_template.nii, to a mnc with nii2mnc and use this in your statistical analyses.

## Checking your mask

View your mask on your template average.

`Display <template.mnc> -label mask_on_template.mnc`

Switch the background image to greyscale. 

If your mask seems to fall over the edge a bit, like the example, you may need to erode it. 

![image](https://user-images.githubusercontent.com/43609456/83078981-d29fd100-a048-11ea-8bd9-ff3b6217240c.png)

In the terminal, type:
`mincmorph -erosion mask_on_template.mnc eroded_mask.mnc`

This will perform a single erosion on the mask and output the file eroded_mask.mnc. 

You can then display this the same way and visually compare the results!

![image](https://user-images.githubusercontent.com/43609456/83079190-4c37bf00-a049-11ea-8927-74ae47f3785a.png)
