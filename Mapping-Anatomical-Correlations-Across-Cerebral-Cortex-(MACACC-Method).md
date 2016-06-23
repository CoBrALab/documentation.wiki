# Mapping Anatomical Correlations Across Cerebral Cortex (MACACC Method)

This tutorial is for applying Jason Lerch's method "MACACC" on any cortical thickness data you have. If you use it or want more details on the technique, use:

Lerch, J. P., Worsley, K., Shaw, W. P., Greenstein, D. K., Lenroot, R. K., Giedd, J., & Evans, A. C. (2006). Mapping anatomical correlations across cerebral cortex (MACACC) using cortical thickness from MRI. Neuroimage, 31(3), 993-1003. [Link](http://www.bic.mni.mcgill.ca/~jason/reprints/Lerch2006MACACC.pdf)

In short, MACACC is used to find cortical thickness correlations of a seed vertex with whole brain vertices. This means that we will correlate the cortical thickness (in mm) from a vertex against all vertices in the brain and find if there are significant similarities with local and non-local cortical areas.

The technique is simple in the application, the problem is finding a right seed to study and the conclusions you draw from it, and this will depend on your scientific questions and hypotheses. 

## Cortical Thickness Data

First you need to run the Cortical Thickness Pipeline using `CIVET` and have the database in `R`. This is explained in another subject in this wiki.

## Localize a seed vertex of interest

This part is the most important. You cannot do this at random or correlate everything and find some map that fits your story. I recommend having a seed of interest based on your CT results (i.e. significant group differences), based on the bibliography or based on meta-analysis websites such as [Neurosynth](http://neurosynth.org). 

Once you have a region of interest, localize the vertex point using `Display` (minc-tookit) and write down the specific number (i.e. `13088`). You can write it in R as a variable `seed=13089`. Notice it's the same `number + 1` because `R` starts at `1` while Display starts at `0`. Remember you can have more than one seed per brain, sometimes you want the same point for both hemispheres, or sometimes you are interested in more than one seed.

'Insert Figure 1'

## Perform Correlations

Make sure you have the RMINC package loaded. In `R`, the equivalent for Pearson's Correlation is the use of a Linear Model. In `R`, the formula looks like this:

```

R > macacc_corr <- vertexLm(left_ct ~ seed, dataset)

```

