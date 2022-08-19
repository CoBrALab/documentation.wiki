# Computers

[Software Carpentry Lessons](http://software-carpentry.org/lessons/) covers the shell, R, python and git.

Additional resources from SciNet's Virtual Summer Training Program: (free for SciNet/Niagara users, usually runs from June-August - would highly recommend signing up for any courses that interest you!)
* [Intro to supercomputing (+ Niagara)](https://www.youtube.com/watch?v=gkMma643l1k&list=PLZRRlbOTxTmB7yHzOAYegnWLjS2_1o8xA&index=28)
* [Advanced intro to the Linux command-line interface](https://www.youtube.com/watch?v=eLF598YqbFw&list=PLZRRlbOTxTmB7yHzOAYegnWLjS2_1o8xA&index=24) (NOTE: this video assumes some knowledge about the basic commands for working with files and folders; please refer to the Software Carpentry lesson on the Unix Shell for a comprehensive beginner-oriented tutorial)

The [SciNet YouTube Channel](https://www.youtube.com/c/SciNetHPCattheUniversityofToronto) has videos for the other courses of the Virtual Summer Training Program as well, most of which build on knowledge from the two above.

A text-based mystery to learn bash
[Command line mystery](https://github.com/veltman/clmystery#the-command-line-murders)

[The Pirates Guide to YaRrr](https://bookdown.org/ndphillips/YaRrr/)

Intro to data preprocessing in Python; log in to CIC computer and navigate to the following directory: `/data/chamal/projects/nadia/intro_data_preprocessing_python`

### Preparing/processing raw T1w scans for brain structural analyses: Where to start
A common starting point for new T1w MRI projects is comparing cortical macrostructural measures (cortical thickness, surface area, etc.) between individuals or groups. If you have a raw dataset that you're not sure what to do with, below are links to our documentation for the typical workflow steps for transforming it into a useful format and obtaining the basic processed outputs we use for statistical analyses. QC = quality control
1. [Manual motion QC of raw T1w volumes](https://github.com/CoBrALab/documentation/wiki/Motion-Quality-Control-(QC)-Manual)
2. [Image preprocessing using minc-bpipe-library](https://github.com/CoBrALab/minc-bpipe-library) (outputs include things like brain masks and bias field-corrected brain volumes, which can improve the performance of any subsequent processing/analysis pipelines, like CIVET and MAGeT)
3. Image processing for cortical surface extraction and analysis: [running](https://github.com/CobraLab/documentation/wiki/Cortical-Thickness-&-Surface-Analysis-with-CIVET) and [QCing outputs](https://github.com/CoBrALab/documentation/wiki/CIVET-Quality-Control-Guidelines) of the CIVET pipeline 

Most structural MRI tools used in the lab require that your images be in MINC format. See [here](https://github.com/CoBrALab/documentation/wiki/QC-and-fix-MRIs-converted-from-other-formats#convert-mris-from-other-formats) for how to convert different file types to .mnc.


## How to think like hackers/coders and ask good questions

https://www.chiark.greenend.org.uk/~sgtatham/bugs.html

http://www.catb.org/~esr/faqs/smart-questions.html

https://en.wikipedia.org/wiki/XY_problem

https://stackoverflow.com/help/minimal-reproducible-example


# Writing Clearly

[Strunk and White, The Elements of Style](http://www.amazon.ca/dp/020530902X)

[The Sense of Style: The Thinking Persons Guide to Writing in the 21st Century, Steven Pinker](http://www.amazon.ca/dp/0670025852)

[Style Exercises for Technical Writers](http://www.sfu.ca/~whitmore/style/)

# Organization

[Getting Things Done, David Allen](http://www.amazon.ca/dp/B00KWG9M2E)

[Getting Things Done for Academics](https://rtalbert.org/gtd/)

# Statistical Learning

[Introduction to Statistical Learning](http://www-bcf.usc.edu/~gareth/ISL/)

[Elements of Statistical Learning](http://statweb.stanford.edu/~tibs/ElemStatLearn/)

[RPsychologist Guide to mixed-effect models](https://rpsychologist.com/r-guide-longitudinal-lme-lmer)

[Covariance explained intuitively](https://stats.stackexchange.com/questions/18058/how-would-you-explain-covariance-to-someone-who-understands-only-the-mean)

[Quantitative Methods for Linguistic Data (Good coverage of R modelling, including lmer)](http://people.linguistics.mcgill.ca/~morgan/qmld-book/lmem.html)

[Statistical Methods for Data Science - Elizabeth Purdom](https://epurdom.github.io/Stat131A/book/)

# Linear Algebra

[3Blue1Brown's beautifully visualized Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)

# Textbooks

[R for Data Science ](https://r4ds.had.co.nz/index.html)

# Academic Papers

Resources on browsing academic literature:
- https://www.connectedpapers.com

Seminal papers on CIVET

- http://www.ncbi.nlm.nih.gov/pubmed/17097767

- http://www.ncbi.nlm.nih.gov/pubmed/15896981

- http://www.ncbi.nlm.nih.gov/pubmed/15537673

A good start would be our recent articles (Winterburn 2013, Chakravarty 2013, Pipitone 2014, Park 2014, Raznahan 2014).

Globally, I would say:

Collins and Pruessner NeuroImage 2010

This little ditty from Thompson and Toga: http://www.ncbi.nlm.nih.gov/pubmed/17115077

This little ditty from Paus, Keshavan, and Giedd http://www.ncbi.nlm.nih.gov/pubmed/?term=paus+keshavan+and+giedd

http://www.ncbi.nlm.nih.gov/pubmed/15148381

http://www.ncbi.nlm.nih.gov/pubmed/?term=how+does+your+cortex+grow


From an animal imaging stand point:

http://www.ncbi.nlm.nih.gov/pubmed/16084741

http://www.ncbi.nlm.nih.gov/pubmed/18502665

http://www.ncbi.nlm.nih.gov/pubmed/18387826

Alzheimer's disease:

http://www.ncbi.nlm.nih.gov/pubmed/23036450

http://www.ncbi.nlm.nih.gov/pubmed/24179747

CIVET:

http://www.ncbi.nlm.nih.gov/pubmed/15896981

http://www.ncbi.nlm.nih.gov/pubmed/16624590

http://www.ncbi.nlm.nih.gov/pubmed/15588607

http://www.ncbi.nlm.nih.gov/pubmed/19733347

http://www.ncbi.nlm.nih.gov/pmc/articles/PMC2678742/

Image Registration:

http://www.ncbi.nlm.nih.gov/pubmed/23756204

http://www.ncbi.nlm.nih.gov/pubmed/19195496

Other:

http://www.ncbi.nlm.nih.gov/pubmed/19733347

## Misc Technical

https://www.alecjacobson.com/weblog/?p=1146

