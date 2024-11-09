Quality Control and Quality is a an essential component of all types of scientific research.
The outcomes of specific statistical hypothesis testing relies on both the overall quality
of the data collected, and detection and removal of outliers, which can unduly impact typical
parametric tests.

This document is intended as a guide to the general process of "how to do QC/QA", and while it
provides examples, will not be a comprehensive guide to evaluating the correctness of any specific
data, or steps within a pipeline. Links will be provided wherever possible to guides which do
provide extensive examples and guidance for specific data.

## General principles

The ultimate goal of Quality Control is to determine a true/false signal for the inclusion/exclusion
of a specific piece of data within a given analysis. Such a decision is ultimately binary, however
some data is more or less valuable in terms of rarity, and in some cases, "perfect" data may simply
be unavailable, hence "grading" data on an ordinal scale from "terrible" to "perfect" gives one
more flexibility in making decisions about inclusion/exclusion. The exact number of steps is
ultimately determined by one's ability to differentiate grades of quality/error, which depends
on both the type of data being evaluated, and the individual.

### Consistency and Reproducibility

#### Scales

Quality Control can be thought of as a measurement process of its own, and hence thought of in terms of
intra- rand inter-rater reliability. One should choose a grading scheme for quality assessments which under
blinded conditions can be reproduced in intra-rater tests, and (after training and practice) be reproducible
by others, as well as consistent across time. Thus, we have a tension between ease of rating (favouring binary pass/fail scales)
and capture of variability (favouring many individual grading values)

#### Presentation

In order to maximize reproducibility of ratings, variation of evaluation methods should be minimized. Views of the data should
be presented with consistent orientation, intensity, contrast and field-of-view.  Data variation not directly indicative of
quality markers under evaluation should be standardized. This means that **the best condition to evaluate some**
**types of "raw" data may be after some preprocessing has been applied.**

### Time

Sufficient time should be spent on QC to ensure the goals of Consistency and Reproducibility, while balancing
the demands of productivity. Optimizing a highly refined and detailed QC process is well and good for a 30-subject study, but
consider the implications of such a process applied to a 10,000 subject study. Translatable methods at any scale allow for
comparable best practices across many studies. **Do not let the perfect be the enemy of the good.**

#### "Quick" QC

A "Quick" QC should be performed immediately after all data collection for the purposes of monitoring processes and detecting
failures of machinery and procedures. This quick check takes on an important additional dimension in the case of human data, where
researchers are ethically expected to report incidental findings for medical follow up. This quick QC is not a substitute for the
comprehensive reproducible process.

## General Processes

