### This is for conducting a power analysis for experimental design.

So! You're probably here because you want to do a power analysis!

No? You just found this page? Well, you should want to do a power analysis! 

A power analysis is important for good experimental design, as it allows you to estimate the sample size you will need to detect an effect of a given size. To read more about the justification, check out this page: https://www.statmethods.net/stats/power.html

To do this power analysis, we will be using an R package called pwr. Your power analysis will depend on the type of test you intend to do. This page will conduct a power analysis for a linear model. This link provides additional information: https://cran.r-project.org/web/packages/pwr/vignettes/pwr-vignette.html

First load pwr:

`library(pwr)`

The best way to conduct a power analysis is with previous data from a similar experiment, or even some pilot data. This provides estimates of the effect size and distribution of the data. Once you've loaded your data you're ready to go!

First I will run a linear model for the test I want to do the power analysis for in order to extract the stats I need.

`ppi_lm <- summary(lm(PP9_MAX~new_groups + sex, data = ppi_adol_e))`


In this case, my independent variable is called PP9_MAX, and I am examining both the experimental condition (new_groups) and sex. Always run the power analysis for your most complicated model. 

If you call the summary of the linear model, you should see something like this:
```shell
> ppi_lm

Call:
lm(formula = PP9_MAX ~ new_groups + sex, data = ppi_adol_e)

Residuals:
    Min      1Q  Median      3Q     Max 
-49.265 -10.467  -0.537  12.075  47.109 

Coefficients:
                Estimate Std. Error t value Pr(>|t|)    
(Intercept)       41.777      5.568   7.502 3.78e-09 ***
new_groupsPOL_E  -20.947      6.135  -3.414  0.00148 ** 
sexmale           -2.900      6.135  -0.473  0.63899    
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 19.81 on 40 degrees of freedom
Multiple R-squared:  0.2258,	Adjusted R-squared:  0.187 
F-statistic: 5.832 on 2 and 40 DF,  p-value: 0.005991
```

Now we will use these stats to supply the degrees of freedom and estimated effect size to the power analysis.

`#create f2 and u based on those stats
my_f2 <- ppi_lm$r.squared/(1-ppi_lm$r.squared)
my_u <- ppi_lm$fstatistic[2]`

f2 represents the effect size, which is r^2/(1-r^2). Summary() of lm() gives us r^2, so we can simply plug this into the equation to generate f2. u is the numerator degrees of freedom, or the second entry for fstatistic in summary() of lm(). Now we have everything we need for the power analysis.

`#run power analysis
ppi_pwr <- pwr.f2.test(u = my_u, f2 = my_f2, sig.level = 0.05, power = 0.8)`

You can choose your own significance and power levels. The former represents P(Type I error) = probability of finding an effect that is not there, while the latter represents 1 - P(Type II error) = probability of finding an effect that is there. 0.05 and 0.8 are pretty standard. 

So, if you call ppi_pwr, you should see something like this:

```shell
> ppi_pwr

     Multiple regression power calculation 

              u = 2
              v = 33.21288
             f2 = 0.2915869
      sig.level = 0.05
          power = 0.8
```

But how do you interpret the output? Well, u, f2, sig.level, and power are just reflecting your inputs, but v is the variable of interest! It represents the number of error degrees of freedom: v=n−u−1. We are trying to find n, or our population size, so we're not quite there yet.

We know that n=v+u+1, so let's implement this. 

`ppi_n_fin <- ceiling(ppi_pwr$v + ppi_pwr$u + 1)`

I used ceiling() because I want to round up so I include whole mice only. Moment of truth, what is ppi_n_fin?

For me it's 37! 

Remember, I have 4 groups (2 conditions, 2 sexes) so I'll divide this total population by 4 and round that up--I need 10 mice per group to detect an effect of this size, provided my populations have a similar distribution. 

Stay tuned for power analyses for linear mixed effects models!


