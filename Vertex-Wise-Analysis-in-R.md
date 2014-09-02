This guide describes how to analyse relationships between vertices on surfaces produced by CIVET, and other subject variables. 

1. Create an average surface from data that has been processed through CIVET
2. Change the directory to the place where want to store analysis
3. Use the command average_surfaces to create an average surface -> make a surface for left and right surfaces separately: 
    ```
    average_surfaces  average_lh.obj none none 0 /projects/jp/civet/output/*/surfaces/nov23_*_gray_surface_rsl_left_81920.obj
    average_surfaces  average_rh.obj none none 0 /projects/jp/civet/output/*/surfaces /nov23_*_gray_surface_rsl_right_81920.obj
    ```

4. Check the surfaces in brain-view2 to be certain they are pretty

   ```
   brain-view2 average_lh.obj average_rh.obj 
   ```

5. Start the vertex-wise analysis
6. Start R
7. Load the RMINC library

   ```r
   library(RMINC)
   ```

8. Read in your datafile. Before you do this, make sure that you data file has the civet id's, and also the independent values and the covariates

   ```r
   gf <- read.csv('TBSS_MRI137_gx_5dec2011.csv')
   ```

9. You access each column using the $ character. E.g: to print out all the age variables, do:

   ```r
   gf$Age
   ```

10. Print out a summary of these variables

   ```r
   summary(gf$Age)
   ```

11. Create a data table for the vertex-wise analysis

   ```r
   gf$left_thickness <- paste("/projects/jp/civet/output/", gf$CIVET_ID,"/thickness/nov23_", gf$CIVET_ID, "_native_rms_rsl_tlink_20mm_left.txt", sep="")
   ```

12. Print filenames to terminal

   ```r
   gf$CIVET_ID
   ```

13. Check to see if the files actually exist. Now we're ready for vertex-wise stats

   ```r
   vs <- vertexLm(left_thickness ~ MIR137_rs16115579_code + Age, gf)
   ```

14. Write the table out to a file 

   ```r
   write.table(file="left_thickness_by_genotype.txt", vs, col.names=FALSE, row.names=FALSE)
   ```

15. Check the output in another terminal using brain-view2

   ```r
   brain-view2 average_lh.obj left_thickness_by_genotype.txt
   ```

16. Correct for multiple comparisons

   ```r
   vs[is.nan(vs)]<-0
   vertexFDR(vs)
   ```