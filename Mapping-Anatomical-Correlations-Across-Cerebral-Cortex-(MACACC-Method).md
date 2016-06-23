# Mapping Anatomical Correlations Across Cerebral Cortex (MACACC Method)

This tutorial is for applying Jason Lerch's method "MACACC" on any cortical thickness data you have. If you use it or want more details on the technique, use:

Lerch, J. P., Worsley, K., Shaw, W. P., Greenstein, D. K., Lenroot, R. K., Giedd, J., & Evans, A. C. (2006). Mapping anatomical correlations across cerebral cortex (MACACC) using cortical thickness from MRI. Neuroimage, 31(3), 993-1003. [Link](http://www.bic.mni.mcgill.ca/~jason/reprints/Lerch2006MACACC.pdf)

In short, MACACC is used to find cortical thickness correlations of a seed vertex with whole brain vertices. This means that we will correlate the cortical thickness (in mm) from a vertex against all vertices in the brain and find if there are significant similarities with local and non-local cortical areas.

The technique is simple in the application, the problem is finding a right seed to study and the conclusions you draw from it, and this will depend on your scientific questions and hypotheses. 

## Cortical Thickness Data

First you need to run the Cortical Thickness Pipeline using CIVET and have the database in R. This is explained in another subject in this wiki.

## Localize a seed vertex of interest

This part is the most important. You cannot do this at random or correlate everything and find some map that fits your story. I recommend having a seed of interest based on your CT results (i.e. significant group differences), using the bibliography or using meta-analysis websites such as [Neurosynth](http://neurosynth.org). 
