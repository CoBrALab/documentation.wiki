After processing your MRI data you may be wondering to yourself, what is the most appropriate statistical model to explain the variance in my data?

Here I will go through the steps necessary to compare models based on best fit of the data. For example, if you have longitudinal data and are unsure how to fit the effect of time, you may want to compare a linear to a quadratic fit (old example). Alternatively, you could compare two models with varying complexity, as in the first example. The preferred method implements the AIC as described first, but the older method is included at the bottom as well. 

### AIC 
--Please note, for now this can only be implemented for mincLMERs--

Here we compare one model that interacts timepoint (age) and treatment including sex as a covariate with a second model that interacts age, sex, and treatment.  

You will need to load the following libraries in R:
```R
> library(RMINC)
> library(lme4)
```

First define a function to calculate AIC: 

```R
AIC_summary <-
  function(mmod)
    c(RMINC:::fixef_summary(mmod), AIC = extractAIC(mmod)[2])
```

Then, run both of the models you are interested in comparing. 

```R
mlm <-
  mincLmer(jacobians ~ Treatment * age + Sex + (1|ID)
          , data = data
          , summary_type = AIC_summary)
mlm2 <-
  mincLmer(jacobians ~ Treatment * age * Sex + (1|ID)
          , data = data
          , summary_type = AIC_summary)
```

When they have run completely, write the AIC columns to minc files thus:

```R
mincWriteVolume(mlm, “model1_AIC.mnc”, column = ‘AIC’)
mincWriteVolume(mlm2, “model2_AIC.mnc”, column = ‘AIC’)
```

Then, open a terminal and load minc-toolkit

In your terminal, type: 

```minccalc -expression 'A[0]<A[1]?1:2' model1_AIC.mnc model2_AIC.mnc winnermap.mnc```

In this expression, A[0] is the first .mnc file you enter (model1_AIC.mnc). A[1] is the second (model2_AIC.mnc). This expression will compare A[0] to A[1] at each voxel and create an output mnc (winnermap.mnc) showing at each voxel which model is better. For AIC, a smaller value indicates a better model. If A[0] is less (better) than A[1], that voxel receives a value of 1. If not, that voxel receives a value of 2. Then, we can Display winnermap. 

```Display winnermap.mnc```

![winnermap](https://user-images.githubusercontent.com/43609456/82259149-1b5cd900-9929-11ea-8517-efb98f5d0ba3.png)

Areas that are black indicate model1 is a better fit. Areas that are white indicate model2 is a better fit.

 In some cases it may be obvious which model is better, but in this example both maps account for a fairly equal amount of the image. Two things can help you decide which model to end up using. First: pay attention to areas that may be subject to motion artefacts, for example dorsal, posterior areas. Second: check if one model is more symmetrical. In this case, I chose model 1. 

### Old Comparison method (still valid)

You will need to load the following libraries in R:
```R
> library(RMINC)
> library(splines)
> library(lme4)
```
Once you've set up your data frames, you will run your first, most simple model. Here I am modelling a linear age term using nonlinear splines. When comparing models with different fixed effects, as we will in this example, you should set `REML=FALSE`. You would use `REML=TRUE` if you are comparing models with different random effects, or when performing your actual statistical analysis. 

`mod_lin = mincLmer(abs_jac ~ ns(age,1) + (1|mouse_id), mask=mask, REML=FALSE)`

Next, you will estimate your degrees of freedom, and perform a False Discovery Rate (FDR) correction on your model:
`fdr_mod_lin = mincFDR(mincLmerEstimateDF(mod_lin))`

Next, you will run your more complex model. In this case, it I am fitting a quadratic age term followed by the degrees of freedom estimation and FDR correction:

`mod_quad = mincLmer(abs_jac ~ ns(age,2) + (1|mouse_id), mask=mask, REML=FALSE)`
`fdr_mod_quad = mincFDR(mincLmerEstimateDF(mod_quad))`

Now you are ready to compare models. We will use the log likelihood ratio test. The simpler model goes first, the more complex model goes second:

`linvsquad = mincFDR(mincLogLikRatio(mod_lin,mod_quad))`

Here is an example result from this comparison. In this case, the quadratic model is significantly better at explaining the variance in my data at q=0.01: 
```R
Degrees of Freedom: 3 
FDR Thresholds:
       mod_quad
0.01 11.955936
0.05  8.221689
0.1   6.567381
0.15  5.577953
0.2   4.862967
```
Next, you have to visualize where in the brain your new model best fits your data. To do so, you will output your model comparison results as a minc file:
`mincWriteVolume(buffer = linvsquad, column = "mod_quad", output.filename = "model_comp_lin_vs_quad.mnc", like.filename = "second_level-nlin-3.mnc")`

Finally, you will use Display to overlay your model_comp_lin_vs_quad.mnc file over your nlin-3.mnc average. 

<a href="https://ibb.co/gTzqj7"><img src="https://preview.ibb.co/fofKcS/cohort4.png" alt="cohort4" border="0"></a>

Here I have set my q-value threshold to 0.05. Areas in white/color are areas in which the more complex model (i.e. quadratic) better fits the data. 