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