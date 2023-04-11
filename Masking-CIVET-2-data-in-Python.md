# Masking vertex-wise CIVET outputs

CIVET outputs cortical thickness values from 40 962 vertices per hemisphere. CT values at some of these vertices (i.e., the medial wall) are unstable, so we don't want them to influence PLS latent variables, NMF components, etc.

The function below creates a "brain matrix" with vertex-wise CT values for a set of subjects, excluding the midline vertices. This was done in the context of PLS, but the same idea applies to any other analysis.


```python

import numpy as np
import os


"""
Get an (n * m) cortical thickness matrix, where:
    n = number of subjects
    m = number of total non-midline vertices (left + right hemisphere)

CT estimates at midline vertices are unstable, so they should be "masked out" of any analysis.

"""

def get_brain_matrix(ct_dir):
    # Load in civet masks
    # 0 at midline vertices, 1 everywhere else
    left_mask = np.loadtxt('/opt/quarantine/resources/CIVET/CIVET_2.0_mask_left_short.txt')
    right_mask = np.loadtxt('/opt/quarantine/resources/CIVET/CIVET_2.0_mask_right_short.txt')

    # Indices of valid vertices (used for masking later)
    left_indices = np.where(left_mask==1)
    right_indices = np.where(right_mask==1)

    # Load in subject IDs we want for the analysis
    subject_ids = os.listdir(ct_dir)

    # Define "brain" matrix
    # Will be of size (n, m)
    # Where n = number of subjects, m = number of stable vertices (values=1 in both masks)
    subjects = len(subject_ids)
    vertices = int(np.sum(left_mask) + np.sum(right_mask))
    brain_matrix = np.zeros((subjects, vertices))


    # For a given subject index
    for n in range(subjects):
        # Get subject ID
        subject = subject_ids[n]

        # Load and mask vertex-wise CT values from the left and right hemisphere
        left_thickness = np.loadtxt(f'{ct_dir}/{subject}/thickness/{subject}_native_rms_rsl_tlaplace_30mm_left.txt')
        left_thickness = left_thickness[left_indices]

        right_thickness = np.loadtxt(f'{ct_dir}/{subject}/thickness/{subject}_native_rms_rsl_tlaplace_30mm_right.txt')
        right_thickness = right_thickness[right_indices]

        # Concatenate the CT values, fill in a given row of the brain matrix
        # Here, left vertices come before right, but this is arbitrary
        brain_matrix[n,:] = np.concatenate((left_thickness, right_thickness), axis=0)
    

    # Save matrix
    np.savetxt('/path/to/output/filename.txt', brain_matrix, fmt='%f')



if __name__ == "__main__":
    # ct_dir should include one folder for each subject

    ### WARNING: ###
    # This assumes you *want* to include every subject in the CIVET output folder. Some may not pass QC, etc.
    # So, make sure to move any "invalid" subjects out of ct_dir, or input a separate list of subjects you want to include.

    ct_dir = '/path/to/civet/outputs/'
    get_brain_matrix(ct_dir)


```




# "Unmasking" PLS, etc. outputs

After running an analysis, we want to visualize, e.g., the vertices contributing to a PLS latent variable. To do this, we need to map the outputs from each hemisphere back to a 40 962-dimensional array, with 0s in spots corresponding to midline vertices, so a function like [create_civet_image.sh](https://github.com/CoBrALab/documentation/wiki/Cortical-Thickness-&-Surface-Analysis-with-CIVET#visualizing-results-using-create_civet_imagesh) works properly.

The first function below "unmasks" vertex-wise bootstrap ratios (feature stability) for each significant latent variable from a PLS analysis, then plots these results using create_civet_image.sh. Again, this exact code won't work in every context, but the same idea can be generalized to outputs from other vertex-wise analyses.


```python

import numpy as np
import os
import pandas as pd


"""
Get vertex-wise bootstrap ratios that can easily be visualized with create_civet_image.sh

Takes the (vertices * LVs) matrix of bootstrap ratios output from PLS and:

1. Splits weights by latent variable (keeping the ones corresponding to significant LVs)
2. Splits weights by hemisphere
3. "Unmasks" weights (i.e., marks locations of midline vertices with a 0), so they can be accurately plotted

"""

def get_weights_for_plots(output_dir, p_thresh=0.05):
    # Load in civet masks
    # 0 at unstable midline vertices, 1 everywhere else
    left_mask = np.loadtxt('/opt/quarantine/resources/CIVET/CIVET_2.0_mask_left_short.txt')
    right_mask = np.loadtxt('/opt/quarantine/resources/CIVET/CIVET_2.0_mask_right_short.txt')

    # Get indices of the masks with a valid vertex
    left_indices = np.where(left_mask==1)
    right_indices = np.where(right_mask==1)

    # Useful variables: total vertices, and total non-midline vertices, for each hemisphere
    # Using the left mask for this, but it's the same for both
    total_vertices = left_mask.shape[0]
    included_vertices = int(left_mask.sum())


    # Load in BSR, of shape (vertices * LVs)
    bootres_x_weights_normed = np.genfromtxt(f"{output_dir}/bootres_x_weights_normed.csv", delimiter=',')

    # Load in pvals, one for each LV, then find out how many are significant (< our defined threshold)
    permres_pvals = np.genfromtxt(f"{output_dir}/permres_pvals.csv", delimiter=',')
    sig_lvs = (permres_pvals <= p_thresh).sum()


    # Make an output directory to store "plotabble" weights
    os.makedirs(f'{output_dir}/bsr_to_plot/', exist_ok=True)

    
    # For each significant LV
    for lv in range(sig_lvs): 
        # Make an output directory (for index 0, this is LV 1)
        lv_output_dir = f'{output_dir}/bsr_to_plot/LV_{lv+1}'
        os.makedirs(lv_output_dir, exist_ok=True)

        # Pre-define an empty array for each hemisphere
        left_vertices = np.zeros((total_vertices,))
        right_vertices = np.zeros((total_vertices,))

        # Then fill at non-midline indices with the relevant BSR values
        # Based on how I made the brain_matrix (above), the first half of the rows include left hemisphere values, and the second half include right hemisphere values
        left_vertices[left_indices,] = bootres_x_weights_normed[0:included_vertices, lv]
        right_vertices[right_indices,] = bootres_x_weights_normed[included_vertices:, lv]  


        # Save (as .csv with a header using pandas, since create_civet_image.sh seems to prefer this)
        left_vertices = pd.Series(left_vertices)
        right_vertices = pd.Series(right_vertices)
        left_vertices.to_csv(f'{lv_output_dir}/left_vertices.csv', header=['BSR'])
        right_vertices.to_csv(f'{lv_output_dir}/right_vertices.csv', header=['BSR'])
    


"""
Plot vertex-wise bootstrap ratios for each significant LV

Some BSR thresholds (i.e., minimum BSR to plot):
3.29, p = 0.001
2.58, p = 0.01
1.96, p = 0.05
^ just correspond to z-scores

"""

def plot_brain_bsr(output_dir, p_thresh=0.05, bsr_thresh=2.58):
    # List latent variables to plot
    lvs = os.listdir(f'{output_dir}/bootres/to_plot/')

    for lv in lvs:
        # For each LV, get left and right vertices, combine and get the max value (just for a plot label)
        left_vertices = pd.read_csv(f'{output_dir}/bootres/to_plot/{lv}/left_vertices.csv')['BSR'].to_numpy()
        right_vertices = pd.read_csv(f'{output_dir}/bootres/to_plot/{lv}/right_vertices.csv')['BSR'].to_numpy()
        vertices = np.concatenate((left_vertices, right_vertices))
        max_val = round(vertices.max(), 2)
        
        # Plot vertex-wise BSR with create_civet_image.sh
        # Make sure to module load minc-toolkit-v2 and minc-toolkit-extras before this
        image_command = (f"create_civet_image.sh --left-statmap {output_dir}/bootres/to_plot/{lv}/left_vertices.csv:\"BSR\" --right-statmap {output_dir}/bootres/to_plot/{lv}/right_vertices.csv:\"BSR\" --left-thresholds {bsr_thresh},\"MAX\" --right-thresholds {bsr_thresh},\"MAX\" --colourmap /opt/quarantine/resources/colourmaps/RMINC_blue.lut,/opt/quarantine/resources/colourmaps/RMINC_red.lut --colourbar-labels \"{bsr_thresh}\",\"{max_val}\" --left-mask /opt/quarantine/resources/CIVET/CIVET_2.0_mask_left_short.txt --right-mask /opt/quarantine/resources/CIVET/CIVET_2.0_mask_left_short.txt --image-label \"{lv}\" --no-annotate-directions /opt/quarantine/resources/CIVET/CIVET_2.0_icbm_avg_mid_sym_mc_left.obj /opt/quarantine/resources/CIVET/CIVET_2.0_icbm_avg_mid_sym_mc_right.obj {output_dir}/figures/{lv}_brain_bsr_test.png")
        os.system(image_command)



if __name__ == "__main__":
    output_dir = '/path/to/pls/outputs'

    get_weights_for_plots(output_dir)
    plot_brain_bsr(output_dir)

```
