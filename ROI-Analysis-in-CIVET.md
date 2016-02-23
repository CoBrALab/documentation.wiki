# ROI analysis in CIVET

At the moment is quite difficult due to RMINC, but Gabriel made a small workaround.


1. Take a look at the AAL readme, and figure out which ROIs are of interest, note their numbers.
2. Create a "masking AAL" file, by using sed code to replace all labels not of interest with 0 in the AAL_left and AAL_right, while setting all numbers of interest to 1.

Example:

Copy the AAL_atlas TXT and rename it to MASK.

`$ cp AAL_atlas_left.txt AAL_atlas_left_mask.txt`

Repĺace every label with 1s and 0s.

```
$ sed -r -i 's/^(1)$/0/g' AAL_atlas_right_mask.txt (label 1 has to be 0 first otherwise it will pass as part of your mask)
$ sed -r -i 's/^(31|5|9|15|3|6|10|16|32|4)$/1/g' AAL_atlas_right_mask.txt (ROIs)
$ sed -r -i 's/^(27|21|25|7|11|13|23|19|69|17|57|59|61|63|65|67|49|51|53|43|45|47|55|79|81|85|89|83|87|39|33|35|29|28|26|8|12|14|24|20|70|2|18|58|60|62|64|66|68|50|52|54|44|46|48|56|80|82|86|90|84|88|40|34|36|30)$/0/g' AAL_atlas_right_mask.txt (rest of the labels)
```

- Use bc or maybe vertex_math to multiply your thickness/SA files by the mask
- Use those files to do your statistics
- Use the "mask" file you've created in vertexFDR(....., mask="thefile.txt") to limit FDR calculations to only that area.