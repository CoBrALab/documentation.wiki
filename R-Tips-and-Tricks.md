# Create Attractive XY Scatter Plots

This code will allow you to change options for creating and stylizing an XY scatter plot for a simple plot.  In this example we will create a graph of age plotted on the x axis and volume on the y axis.  We will also change the colour of each point to denote age as well as ad a line of best fit and error bar.

![](http://s7.postimg.org/bekr39e9n/github.jpg)

```R
    #install reqired packages for the following
    library(corrplot)
    library(ggplot2)
    library(Hmisc)
    library(reshape2)
    library(plyr)
    library(gplots)
    options(digits=3)
    theme_set(theme_bw(base_size = 20))
```
### The full code:
```R
ggplot(OASIS_masterQC, aes(x=Age, y=L_HippTotal)) + geom_point(aes(colour = Age)) + scale_colour_gradient(guide = "colourbar", low="red", high = "black")+ theme_gray() + xlab(expression(paste("Age (", years, ")"))) + ylab(expression(paste("Left Hippocampus Total Volume (", mm^3, ")"))) + ggtitle("Left Hippocampus Total Volume vs. Age") + geom_smooth(fill = "grey20", colour="blue", method=lm) + scale_y_continuous(limits=c(1800,3200))
```
In the following paragraphs we will deconstruct all of the components of the graph.

The first function is **ggplot** which asks you to specify the csv file you are using (here **OASIS_masterQC**), as well as your **x** and **y** variables (here **Age** and **Left hippocampal volume** respectively) that you will want for the graph.

The **geom_point** function calls the specific graph you would like to create.  Here we are calling the point graph function.  It is also able to create different graphs (e.g. geom_bar for bargraph).  Inside the geom_point function we have an option stating **geom_point(aes(colour = Age)) + scale_colour_gradient(guide = "colourbar", low="red", high = "black")**.  The first part of this statement states that you want to colour each dot by “Age”.  Note you can colour by a specific colour “red” or “green” but here “Age” is written to colour by the variable “Age”.  But what colour will the dots be then?  This is where we write **scale_colour_gradient(guide = "colourbar", low="red", high = "black")** which means that the lower the Age, the more red the dots will be, the higher the Age then the more black the dots will be.  Feel free to choose your own colours here (http://www.stat.columbia.edu/~tzheng/files/Rcolor.pdf).

The **theme_gray()** is important.  Themes can be changed to automatically change a bunch of stylistic components of the graph.  This includes the background chart colour, font size, type etc.  Try typing **theme_** and **touble tap** the tab button and you will see many options (theme_classic, theme_white, etc.).  

The **xlab(expression(paste("Age (", years, ")")))** component of the script basically types out the x label you wish to have.  Note that insertion of the brackets can be difficult.  Follow the format given here and switch in what you wish.  Note that the y label denoted by **ylab(expression(paste("Left Hippocampus Total Volume (", mm^3, ")")))** also has a superscript.  Follow the script syntax in order to create you own superscript.

The **ggtitle("Left Hippocampus Total Volume vs. Age")** section does exactly as it implies; that is, it places a title of your choosing.  Note that the title can be placed in other areas of the graph with additional functions.

Perhaps the most important part of this code is the line that says **geom_smooth(fill = "grey20", colour="blue", method=lm)**.  This section codes for a smooth error line that is filled with the colour “grey20” and a line of best fit  (based on a linear model; i.e. method=lm) with a line that is blue.  Change all these options to create your own style and colour.

The **scale_y_continuous(limits=c(1800,3200))** is the area that places the limits on the entire graph, but only on the y axis.  This means that only the y axis will be constricted to having volumes between 1800 and 3200 mm^3.  Be weary that if there are points that fall outside of the specifications, they will be excluded.  The same can also be done for the x axis.

# Generating Boxplot from Peak Voxel
This code example is useful for generating boxplots at your peak voxel, if you want to highlight group differences (ex: between genotypes as shown below).
You will need the coordinates of your peak voxel x, y, and z (world voxel).
![](http://s11.postimg.org/tbecse7eb/D2_basline_L_STR_Page_1.jpg)
```R
library(RMINC)
library(ggplot2)
##Load in your .csv file 
data = read.csv("/data/scratch/gumeli/D2_KO_Analysis_File.csv")
##You will need to use original jacobians for this as you want the precise location of your voxel.
data$orig_jacobians     <- paste("/data/scratch/gumeli-registration-chain/D2KO/registration-chain/D2KO_processed/RMS.",data$Date.of.scan,"_BGI_D2K",data$Timepoint,data$Genotype,data$Treatment,"_",data$ID,"_FISP","/stats-volumes/RMS.",data$Date.of.scan,"_BGI_D2K",data$Timepoint,data$Genotype,data$Treatment,"_",data$ID,"_FISP-final-nlin_with_additional_inverted_pure_nlin_relative_log_determinant.mnc", sep="")
##Here you must input the coordinates of your peak voxel (ensure that they are world voxels). X is v1, Y is v2, and Z is v3.
filtered.data$stri_voxel = mincGetWorldVoxel(filenames = filtered.data$orig_jacobians, v1 = -2.8, v2 = 2.3, v3 = 2.0 )
str.vox.genotype = subset(filtered.data, filtered.data$QC == 1 )
##Here I am plotting genotype differences. "main": title, "theme_grey": grey color scheme, "base_size=7" for font size.
figure = qplot(Genotype, stri_voxel,geom="boxplot", data=str.vox.genotype, ylab="Relative Volume", xlab=NULL, main='Left Primary \nSomatosensory Cortex') + theme_grey(base_size=7)
figure
##ggsave allows you to save the image as a .pdf; you can choose the width, height, and font size of your figure. 
ggsave(filename="/data/scratch/gumeli/D2-basline-L-PSMC.pdf", device=cairo_pdf, plot=figure, width=35, height=26.25, units="mm", pointsize=7 )
```

# Example of plotting two-level timepoints by faceting.
![](http://s23.postimg.org/v1aipgxmj/exampleplot.png)
```R
ggplot(squeakmean, aes(x=trial, y=mean, colour=treat_group)) + 
  geom_errorbar(aes(ymin=mean-se, ymax=mean+se), width=.1) +
  geom_line() +
  geom_point() +
  facet_wrap(~timepoint, nrow=2) +
  labs(x="Trial#", y="Mean Latency") +
  theme(legend.title=element_blank())
#Plot using squeakmean's data (which has the computed means, sd's, se's, etc,), with x axis as trial number, y axis as the mean of the latencies.
#Plot error bars that are mean -/+ the standard error, with a certain width.
#Facet (or breakdown) the data by timepoint. This creates a new chart for every timepoint (timepoint must be a categorical variable). We want two rows of graphs.
#X axis label is Trial#. Y axis label is Mean Latency.
#Get rid of legend title.
```
# Analysing multiple structure volumes per subject at once and doing FDR correction across multiple volumes at once

This code example is useful to analyse the effect of 'group' across a number of MAGeT volumes. 

```R
library(RMINC)
## Given a standard dataframe with columns 64:128 containing volume measures for subjects (HC and so on)
data$vols<-data[c(64:128)]
## this will write the various structure volumes found in variables 64 to 128 into a matrix called 'vols'

ana<-anatLm(~group, data, data$vols)
## runs a linear model analysis across all those volumes and saves 'F', 'R-squared', 'beta' ,and 't' values.

anatFDR(ana)
## does multiple comparison correction across the entire analysis and determines thresholds for 
## the t-statistics for every model component.

write.csv(ana, "Analysis_by_group.csv")
## writes text file of analysis for further use (to send to collaborator for example)
```

# Plotting the value of a given vertex across subjects

This code example is useful for plotting thicknesses and other vertex-based measurements using R/RMINC.

```R
​library(RMINC)

##Your main datafile, this needs to include subjects identifiers that you used in CIVET
gf = read.csv("path/to/my/data.csv")
gf$left_thickness = paste("path/to/civet/",gf$ID, "/thickness/PREFIX_",gf$ID,"_native_rms_rsl_tlink_20mm_left.txt", sep="")
##This command reads every file listed in gf$left_thickness and loads the data into a matrix
left.vertex.table = vertexTable(gf$left_thickness)

##Plot vertex 10495 thickness versus Age
n = 10495
plot(gf$Age, left.vertex.table[n+1,])
```

# Plotting histograms of t-values with FDR thresholds

A nice way to visualize the t-values and FDR levels for a vertexLm run is to plot them as a histogram, this shows the magnitude of the effects, as well as displaying how many vertices are greater than the FDR thresholds at the same time.

The highlighted areas 1% (dark green) 5% (light green), 10% (yellow) and 20% (red), the legend shows the FDR 5%, Max and Min t-values.

```R
vertexHistogram = function(linmodel, fdrmodel, column ){
  #Generates a nice histogram of vertexLm t-values, with FDR levels labelled
  legendline = c(c("FDR 5%", attributes(fdrmodel)$thresholds["0.05",column]), c("MAX", max(linmodel[,column])), c("MIN", min(linmodel[,column]) )   )
  hist(linmodel[,column],breaks = seq(floor(min(linmodel[,column])),ceiling(max(linmodel[,column])), by=0.25),
       xlab = paste( deparse(substitute(linmodel)), ",", column), main =  paste( deparse(substitute(linmodel)), ",", column))
  legend("topleft", legend = legendline)
  lim <- par("usr")
  rect(lim[1], lim[3], -attributes(fdrmodel)$thresholds["0.01",column], lim[4], border = '#00FF0055', col = '#00FF0077')
  rect(attributes(fdrmodel)$thresholds["0.01",column], lim[3], lim[2], lim[4], border = '#00FF0055', col = '#00FF0077')

  rect(-attributes(fdrmodel)$thresholds["0.01",column], lim[3], -attributes(fdrmodel)$thresholds["0.05",column], lim[4], border = '#00FF0055', col = '#00FF0055')
  rect(attributes(fdrmodel)$thresholds["0.05",column], lim[3], attributes(fdrmodel)$thresholds["0.01",column], lim[4], border = '#00FF0055', col = '#00FF0055')

  rect(-attributes(fdrmodel)$thresholds["0.05",column], lim[3], -attributes(fdrmodel)$thresholds["0.1",column], lim[4], border = '#FFFF0055', col = '#FFFF0055')
   rect(attributes(fdrmodel)$thresholds["0.1",column], lim[3], attributes(fdrmodel)$thresholds["0.05",column], lim[4], border = '#FFFF0055', col = '#FFFF0055')

  rect(-attributes(fdrmodel)$thresholds["0.1",column], lim[3], -attributes(fdrmodel)$thresholds["0.2",column], lim[4], border = '#FF000055', col = '#FF000055')
  rect(attributes(fdrmodel)$thresholds["0.2",column], lim[3], attributes(fdrmodel)$thresholds["0.1",column], lim[4], border = '#FF000055', col = '#FF000055')
}

#vs.lin.left is the output of a vertexLm run
#fdr.lin.left is the output of a vertexFDR on vs.lin.left
#Age is the original name of the model variable

vs.lin.left = vertexLm(left_thickness ~ M.F + Age, data )
fdr.lin.left = vertexFDR(vs.lin.left)


vertexHistogram(vs.lin.left, fdr.lin.left, "tvalue-Age")

```