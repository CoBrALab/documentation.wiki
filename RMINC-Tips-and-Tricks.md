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
  hist(linmodel[,column],breaks = seq(floor(min(linmodel[,column])),ceiling(max(linmodel[,column])),by=0.25), 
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