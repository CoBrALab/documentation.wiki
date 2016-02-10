
This code will allow you to change options for creating and stylizing an XY scatter plot for a simple plot.  In this example we will create a graph of age plotted on the x axis and volume on the y axis.  We will also change the colour of each point to denote age as well as ad a line of best fit and error bar.

![]([IMG]http://i65.tinypic.com/fwniaw.jpg[/IMG])

#install reqired packages for the following
library(corrplot)
library(ggplot2)
library(Hmisc)
library(reshape2)
library(plyr)
library(gplots)
options(digits=3)
theme_set(theme_bw(base_size = 20))

#the full code
ggplot(OASIS_masterQC, aes(x=Age, y=L_HippTotal)) + geom_point(aes(colour = Age)) + scale_colour_gradient(guide = "colourbar", low="red", high = "black")+ theme_gray() + xlab(expression(paste("Age (", years, ")"))) + ylab(expression(paste("Left Hippocampus Total Volume (", mm^3, ")"))) + ggtitle("Left Hippocampus Total Volume vs. Age") + geom_smooth(fill = "grey20", colour="blue", method=lm) + scale_y_continuous(limits=c(1800,3200))

In the following paragraphs we will deconstruct all of the components of the graph.

The first function is ggplot which asks you to specify the csv file you are using (here OASIS_masterQC), as well as your x and y variables (here Age and Left hippocampal volume respectively) that you will want for the graph.

The geom_point function calls the specific graph you would like to create.  Here we are calling the point graph function.  It is also able to create different graphs (e.g. geom_bar for bargraph).  Inside the geom_point function we have an option stating geom_point(aes(colour = Age)) + scale_colour_gradient(guide = "colourbar", low="red", high = "black").  The first part of this statement states that you want to colour each dot by “Age”.  Note you can colour by a specific colour “red” or “green” but here “Age” is written to colour by the variable “Age”.  But what colour will the dots be then?  This is where we write scale_colour_gradient(guide = "colourbar", low="red", high = "black") which means that the lower the Age, the more red the dots will be, the higher the Age then the more black the dots will be.  Feel free to choose your own colours here (http://www.stat.columbia.edu/~tzheng/files/Rcolor.pdf).

The theme_gray() is important.  Themes can be changed to automatically change a bunch of stylistic components of the graph.  This includes the background chart colour, font size, type etc.  Try typing theme_ and touble tap the tab button and you will see many options (theme_classic, theme_white, etc.).  

The xlab(expression(paste("Age (", years, ")"))) component of the script basically types out the x label you wish to have.  Note that insertion of the brackets can be difficult.  Follow the format given here and switch in what you wish.  Note that the y label denoted by ylab(expression(paste("Left Hippocampus Total Volume (", mm^3, ")"))) also has a superscript.  Follow the script syntax in order to create you own superscript.

The ggtitle("Left Hippocampus Total Volume vs. Age") section does exactly as it implies; that is, it places a title of your choosing.  Note that the title can be placed in other areas of the graph with additional functions.

Perhaps the most important part of this code is the line that says geom_smooth(fill = "grey20", colour="blue", method=lm).  This section codes for a smooth error line that is filled with the colour “grey20” and a line of best fit  (based on a linear model; i.e. method=lm) with a line that is blue.  Change all these options to create your own style and colour.

The scale_y_continuous(limits=c(1800,3200)) is the area that places the limits on the entire graph, but only on the y axis.  This means that only the y axis will be constricted to having volumes between 1800 and 3200 mm^3.  Be weary that if there are points that fall outside of the specifications, they will be excluded.  The same can also be done for the x axis.