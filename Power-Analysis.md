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
![Screenshot from 2019-08-23 08-47-24](https://user-images.githubusercontent.com/43609456/63596514-74116800-c589-11e9-84c9-1e075b4e2adf.png)

Now we will use these stats to supply the degrees of freedom and estimated effect size to the power analysis.

`#create f2 and u based on those stats
my_f2 <- ppi_lm$r.squared/(1-ppi_lm$r.squared)
my_u <- ppi_lm$fstatistic[2]`

f2 represents the effect size, which is r^2/(1-r^2). Summary() of lm() gives us r^2, so we can simply plug this into the equation to generate f2. u is the numerator degrees of freedom, or the second entry for fstatistic in summary() of lm(). Now we have everything we need for the power analysis.

`#run power analysis
ppi_pwr <- pwr.f2.test(u = my_u, f2 = my_f2, sig.level = 0.05, power = 0.8)`

You can choose your own significance and power levels. The former represents P(Type I error) = probability of finding an effect that is not there, while the latter represents 1 - P(Type II error) = probability of finding an effect that is there. 0.05 and 0.8 are pretty standard. 

So, if you call ppi_pwr, you should see something like this:

![Screenshot from 2019-08-23 08-58-23](https://user-images.githubusercontent.com/43609456/63596594-96a38100-c589-11e9-808d-fb5351735cd5.png)

But how do you interpret the output? Well, u, f2, sig.level, and power are just reflecting your inputs, but v is the variable of interest! It represents the number of error degrees of freedom: v=n−u−1. We are trying to find n, or our population size, so we're not quite there yet.
![`result of: > ppi_pwr`](https://ibb.co/bXc5cJF)
We know that n=v+u+1, so let's implement this. 

`ppi_n_fin <- ceiling(ppi_pwr$v + ppi_pwr$u + 1)`

I used ceiling() because I want to round up so I include whole mice only. Moment of truth, what is ppi_n_fin?

For me it's 37! 

Remember, I have 4 groups (2 conditions, 2 sexes) so I'll divide this total population by 4 and round that up--I need 10 mice per group to detect an effect of this size, provided my populations have a similar distribution. 

Stay tuned for power analyses for linear mixed effects models!


