<h1> General Instructions </h1>

Please note that the quality control (QC) page of the McConnell Brain Imaging Centre website was referenced in the making of this wiki: (https://www.bic.mni.mcgill.ca/ServicesSoftware/CIVET-2-1-0-Quality-Control)

The overall goal of QC'ing CIVET outputs is to ensure that the processed scans have accurate masks and grey matter (GM)/ white matter (WM) classification. To do so, two types of output files are mainly examined: ‘Verify’ and ‘Clasp’ images.

In the CIVET output folder of each subject, you will find these images in .png format. They can be copied to a new QC folder for visual inspection. E.g.:
   
```shell
> mkdir QC
> cp -v output/*/verify/*verify.png QC/
```

<h3> Verify images </h3> 
<p> Can be found in (output/*/verify/*verify.png). They provide information about the registration of the brain scans. Each row of the image offers a snapshot of the scan at various stages of the pipeline. For our purposes, we will mostly be referencing the fourth row which shows the quality of the cortical surfaces extraction. These images can be examined to evaluate the accuracy of the tissue boundaries, sulci outlines, and brain/non-brain tissue classification. The first row, which shows the linearly registered subject and the second row, which shows the non-linearly transformed subject to the stereotaxic model, may also be referenced to assess the quality of the brain mask (seen as a red outline). Ideally, the brain should fit inside the outline of the mask. The third row shows the tissue classification and can also be referenced in addition to the surface outline images. </p>

<h3> Clasp images </h3> 
<p> Can be found in (output/*/verify/*_clasp.png). They provide information about surface extraction. The first two rows show the white surface, which should be examined for a jagged appearance or pieces of skull attached. The third and fourth rows show the gray matter surface, which should be examined for areas of under-expansion and noticeable overall puffiness of the surface. The white surface should not look very close in shape to the gray matter surface - if this occurs, it likely indicates surface extraction errors. </p>

<p> The last two rows of the Clasp image show cortical thickness tlaplace maps. In general, certain regions of the cortex are expected to be thinner (e.g. somatomotor regions; cooler colour) or thicker (e.g. anterior temporal regions; warmer colour). However, widespread abnormalities in cortical thickness patterns may arise, stemming from motion, poor bias field correction, processing errors, or simply individual variation. Scans with unusual patterns of cortical thickness should be flagged and further examined alongside other CIVET output files such as Laplace images showing convergence of gray surface expansion or Surfsurf images showing intersections of grey and white matter surfaces. </p>


<h3> PyQC Program </h3>

PyQC is a useful tool for efficiently viewing QC images, scoring them, and storing the ratings in a .csv file. Instructions for use can be found here: https://github.com/CoBrALab/PyQC 

If using X2Go or at the CIC:

```shell
> module load PyQC
> PyQC.py *png
```

Use keyboard numbers (1=1; 2=0.5; 3=0) <br />
When finished, File → Save as;  save as .csv 

If using on your own computer (the easiest way to do it remotely):

```shell
> wget https://github.com/CoBrALab/PyQC.git # ensure dependencies are also installed according to GitHub page
> python PyQC.py *png # must be run from directory containing PyQC
```

Note that scrolling through the processed version of the scan in Display may be useful. An alternative way to visualize CIVET outputs is to open the final scans in Display with the extracted surfaces overlaid. This can be done with the following code: 

```shell
> Display final/*tal.mnc surfaces/*{gray,white}_surface_{left,right}*obj 
```
(requires `module load minc-toolkit minc-toolkit-extras` on the CIC)


<h1> QC Rating Scale </h1>
3 point scale: 0 - 0.5 - 1

<h4> 0: Obvious fails </h4>
* Significant errors involving one or many of the following: parts of cortex missing, under-segmentation or over-segmentation of GM/WM,  misclassification of GM/WM or brain/non-brain tissue (e.g. meninges, skull, neck muscles, optic nerve classified as brain). A failed rating may also be given to scans with several less obvious yet decently-sized errors or numerous small errors spread across many slices. <br />
* Obvious pathologies <br />
* Many GM/WM boundary intersections

<h4> 0.5: Minor errors </h4>
* Small parts of GM/WM missed, over- or under- segmented, and/or misclassified <br />
* Ideally minimal and localized to one or few parts of the cortex <br />
* These might be quite common depending on your dataset

<h4> 1: Perfect (or near-perfect) outputs </h4>
* Nice outputs: accurate classification of GM and WM (red and blue lines nicely follow anatomical boundaries), no missing parts of cortex  

<h4> Examples: Rating of 1 </h4>

![Picture_1](https://user-images.githubusercontent.com/79486684/110998419-c7563180-834c-11eb-843f-41497ba8df5d.png)

![Picture_2](https://user-images.githubusercontent.com/79486684/110998659-26b44180-834d-11eb-9f88-6dae2292e8f9.png)

![Picture_3](https://user-images.githubusercontent.com/79486684/110998795-62e7a200-834d-11eb-86a6-6207d5a90ea6.png)

Philadelphia Neurodevelopmental Cohort
![Picture_4](https://user-images.githubusercontent.com/79486684/110998936-9b877b80-834d-11eb-8e0c-2f011a051793.png)

<h4> Examples: Rating of 0.5 </h4>

![Picture_5](https://user-images.githubusercontent.com/79486684/110999311-2d8f8400-834e-11eb-824e-b7aa1190ca3a.png)

![Picture_6](https://user-images.githubusercontent.com/79486684/110999441-62034000-834e-11eb-80f2-094106131eb2.png)

Philadelphia Neurodevelopmental Cohort
![Picture_7](https://user-images.githubusercontent.com/79486684/110999567-8fe88480-834e-11eb-819e-5d315070c21c.png)

![Picture_8](https://user-images.githubusercontent.com/79486684/111000144-827fca00-834f-11eb-9f11-bf8dee7b5290.png)

<h4> Examples: Rating of 0 </h4>

Philadelphia Neurodevelopmental Cohort
![Picture_9](https://user-images.githubusercontent.com/79486684/111000827-c0c9b900-8350-11eb-9dc6-e168f6ff7129.png)

![Picture_10](https://user-images.githubusercontent.com/79486684/111001318-8f052200-8351-11eb-8436-10533ef0a2c5.png)

![Picture_11](https://user-images.githubusercontent.com/79486684/111002030-b7d9e700-8352-11eb-9dca-34237263b60c.png)

![Picture_12](https://user-images.githubusercontent.com/79486684/111002034-b90b1400-8352-11eb-839a-8333e58895cb.png)

![Picture_13](https://user-images.githubusercontent.com/79486684/111002252-1acb7e00-8353-11eb-8057-be7fb687b290.png)

![Picture_14](https://user-images.githubusercontent.com/79486684/111002420-69791800-8353-11eb-8dfb-fde8b1eb554c.png)

<h1> Common Errors </h1>

General note: The recommended CIVET setting '-mask-hippocampus' excludes the hippocampus as part of the cortex. Therefore, this region will not be segmented into GM/WM and should not be considered when assigning QC ratings.

a) Appearance of white matter underestimation in somatomotor areas <br />
In CIVET 2.1.1, cortical myelin in the somatomotor area is often classified as white matter due to the limitations of contrast-based classifiers. This can lead to the appearance of white matter underestimation (seen in the fourth row of the Verify image), where white matter seems to extend beyond the white surface boundary. In such cases, it is useful to reference the unclassified scans in the first row to identify the location of the true white matter boundary within this region. If the placement of the white matter boundary in the fourth row of the image (blue line) appears to follow what is visually identified in the first row, points should not be deducted for this cortical myelin detection, so long as it is localized. </p>

Here, WM appears to be underestimated in the middle slice
![Picture_15](https://user-images.githubusercontent.com/79486684/111004073-4b60e700-8356-11eb-8764-885c3e3551b4.png)

But when we compare the WM boundary outline to that of the same slice from the first row, it seems to match well so we shouldn't be concerned
![Picture_16](https://user-images.githubusercontent.com/79486684/111004159-76e3d180-8356-11eb-8f9d-23af22667c31.png)

b) Ventricles misclassified as GM or WM <br />
![Picture_17](https://user-images.githubusercontent.com/79486684/111008351-e78eec00-835e-11eb-8c38-c2626b7ce6b0.png)

c) Blood vessels <br />
Appear as white spots in the brain, which are often brighter than white matter. You can confirm the presence of blood vessels by opening the raw T1 image in Display and examining the coronal/sagittal/axial views slice by slice. Blood vessels will appear as bright white tubular structures across the brain. Scans which have obvious blood vessels should be selectively rerun with ‘-mask-blood-vessels’ option in CIVET.

Example from the same subject:
![Picture_18](https://user-images.githubusercontent.com/79486684/111010208-c7156080-8363-11eb-9316-302628aa6045.png)

![Picture_19](https://user-images.githubusercontent.com/79486684/111010217-d1375f00-8363-11eb-8aa9-0e92c3e7bbab.png)

d) White surface bridges <br />
Can be observed in the final row of verify.png (surface extraction). What they look like segments of the white surface (blue) outline that “bridge” two areas of white matter via a line or thin loop, where such a bridge doesn’t actually appear to be present based on examining the tissue in the registered raw T1 (first row). </p>

<p> To take them into account for QC, consider the number of white surface bridges visible, whether they are localized to one slice or found all over the brain, and the overall quality of the surface extraction aside from this artifact in the subject. e.g., the presence of 1-2 white surface bridges in a subject which are either very minor/small or localized to only one area of the brain, accompanied by an otherwise good surface extraction, likely doesn’t warrant a Fail rating. </p>

<p> What they mean: An issue with surface extraction, which could be due to several reasons. If your inputs to CIVET aren’t limited to subjects who passed motion QC, motion in the raw T1 could be a contributing factor. Alternatively, if the inputs are clean, but you consistently notice this artifact in your dataset or find yourself failing multiple subjects due to white surface bridges, you may need to adjust the bias field correction procedure for your data. It is also worth examining the scan for blood vessels, as white matter bridges can often appear near blood vessel spots. </p>

![Picture_21](https://user-images.githubusercontent.com/79486684/111005457-d8a53b00-8358-11eb-96fa-d26a4c90eb1b.png)

e) GM underestimation in temporal pole
![Picture_22](https://user-images.githubusercontent.com/79486684/111009870-c0d2b480-8362-11eb-948a-8ddad2824867.png)

f) GM underestimation in frontal pole
![Picture_24](https://user-images.githubusercontent.com/79486684/111008809-e7432080-835f-11eb-8bd9-1d230a76ed8c.png)

g) WM poorly outlined <br />
![Picture_26](https://user-images.githubusercontent.com/79486684/111009928-eeb7f900-8362-11eb-8208-4e0a8a59a4a6.png)


