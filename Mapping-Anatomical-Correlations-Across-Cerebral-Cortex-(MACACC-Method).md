# Mapping Anatomical Correlations Across Cerebral Cortex (MACACC Method)

This tutorial is for applying Jason Lerch's method "MACACC" on any cortical thickness data you have. If you use it or want more details on the technique, cite:

_Lerch, J. P., Worsley, K., Shaw, W. P., Greenstein, D. K., Lenroot, R. K., Giedd, J., & Evans, A. C. (2006). Mapping anatomical correlations across cerebral cortex (MACACC) using cortical thickness from MRI. Neuroimage, 31(3), 993-1003. [Link](http://www.bic.mni.mcgill.ca/~jason/reprints/Lerch2006MACACC.pdf)_

In short, MACACC is used to find cortical thickness correlations of a seed vertex with whole brain vertices. This means that we will correlate the cortical thickness (in mm) from a vertex against all vertices in the brain and find if there are significant similarities with local and non-local cortical areas.

The technique is simple in the application, the problem is finding a right seed to study and the conclusions you draw from it, and this will depend on your scientific questions and hypotheses. 

## Cortical Thickness Data

First you need to run the Cortical Thickness Pipeline using `CIVET` and have the database in `R`. This is explained in another subject in this wiki.

## Localize a seed vertex of interest

This part is the most important. You shouldn't do this at random or correlate everything and find some map that fits your story. I recommend having a seed of interest based on your CT results (i.e. significant group differences), based on the bibliography or based on meta-analysis websites such as [Neurosynth](http://neurosynth.org). There is, however, a way to do this without a prior hypothesis (see below MACACC-Strength).

Once you have a region of interest, localize the vertex point using `Display` (minc-tookit) and write down the specific number (i.e. `13088`). You can write it in R as a variable `seed_point=13089`. Notice it's the same `number + 1` because `R` starts at `1` while Display starts at `0`. Remember you can have more than one seed per brain, sometimes you want the same point for both hemispheres, or sometimes you are interested in more than one seed.

'Insert Figure 1'

Create a `vertexTable` for each the right and left hemispheres cortical thickness if it doesn't exist already.

```
R > lh_ct_table <- vertexTable(left_ct)
```

Then, make a variable (column) showing the CT value at the seed vertex in each subject (row).

```
R > dataset$seed_vertex <- lh_ct_table[seed_point,]
```

## Perform Correlations

Make sure you have the RMINC package loaded. In `R`, the equivalent for Pearson's Correlation is the use of a Linear Model. The formula looks like this:

```
R > macacc_corr <- vertexLm(left_ct ~ seed_vertex, dataset)
```

Where `left_ct` is the left hemisphere cortical thickness variable and `seed_vertex` is the seed variable.

It is recommended to use the FDR-corrected values, therefore:

```
R > vertexFDR(macacc_corr)
```

```
Example of FDR output
```

The important value here is the t-value at FDR 0.05. You will then have t-values but not correlation coefficients. If you want that, look ahead. 

## Look at the MACACC maps

As with the CIVET CT, you need to first export the vertex values and you can plot them in `Display` or `brain-view2`.

```
write.table(macacc_corr ['t-value'], file="macacc_FDR.txt")
```

Threshold the t-value and look at your correlated areas.

'Insert Figure 2'

## Convert r^2 to Correlation Coefficients (r)

You may want to show correlation coefficient maps apart from the t-values. To do this, you need to extract convert the r^2 values to r using this forumla:

```
macacc_r_corr = sqrt(macacc_corr[,"R-squared"])*sign(macacc_corr[,"tvalue-lv1"])
```

Then, write the table

```
write.table(macacc_r_corr, col.names=FALSE, row.names=FALSE, file="macacc_r_corr.txt")
```

The threshold here will be `1` and `-1`.

'Insert Figure 3'

## I have 2 Groups

If you have 2 groups, you can get MACACC maps for each one separately. There is a formula to compare them using interaction (MACACC-Slope), but I haven't seen used in papers yet aside from the core paper.

To do separate MACACC:

```
R >
```

To do the group interaction:


## MACACC-Strength


