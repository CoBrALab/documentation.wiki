A challenge when running `lm` and `lmer` models in R is how does one properly visualize the "significant"
effects found in a model when there are multiple covariates also included in the model.

The quick way to attempt this is ``ggplot(data = data, aes...) + geom_stat(method="lm")`` etc. however
this method cannot handle covariates, which means any model line you produce will not be representative of the
linear model you actually ran.

The `effects` package offers a solution to this, which I will show in the code below.

The way that this visualization is achieved is by "simulating" or "predicting" the
model effects for hypothetical subjects using the `Effect` function. For any predictor
not specified in the `Effect` options to stratify, the prediction will be made for the mean
of the population.

In the below example, we run a model for total GM volume of subject brains, with a spline age effect
a sex effect, a covariate of total brain volume, and random effects of field strength and subject.
When generating an Effects output, we stratify for sex, and generate an age prediction every 1 year
(the default sampling is too sparse). The resulting prediction curve will be for the mean brain volume
of the population subject, since it is not included in the `Effect` stratification call, similarly for
random effects.

The `Effect` output contains the confidence interval for the prediction, so we can plot proper bounds.

```R
library(lme4)
library(ggplot2)
library(effects)
library(lmerTest)

#Load data and such here ##

gmvolume_model = lmer(gmvolume ~ ns(age, 2) + sex + brainvolume + (1|DICOM_field_strength) + (1|subject), data = data)
fitdata_gmvolume = as.data.frame(Effect(c("sex", "age"),gmvolume_model, xlevels=list(age=seq(6,53,1))))

ggplot(data = data, aes(y=gmvolume,x=age, color=sex, group=sex, fill=sex)) +
  geom_point() +
  geom_line(data = fitdata_gmvolume, aes(y=fit)) +
  geom_ribbon(data = fitdata_gmvolume, aes(y=fit, ymin=lower, ymax=upper), alpha=0.4) +
  xlab("Age") +
  ylab(bquote('Gray Matter Volume'~(mm^3))) + 
  labs(fill = "Sex", group="Sex", color="Sex")
```

While this example is done for a lmer call, the lm method is exactly the same.

![gm-age-sex](https://user-images.githubusercontent.com/3001850/86493360-4071a380-bd3f-11ea-8667-da98a06fdfc0.png)
