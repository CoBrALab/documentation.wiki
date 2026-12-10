# synthstrip_N3 on Trillium

[`synthstrip_N3`](https://github.com/CoBrALab/synthstrip_N3) is the lab's preprocessing pipeline for human T1-weighted MRI. It corrects the bias field, removes the skull, standardizes intensities, and registers each scan to MNI space. Most people in the lab use its output for DBM.

This page has four parts. Use the part that matches what you need now:

- **[Tutorial](#tutorial-process-your-first-scan):** you have never run synthstrip_N3. Process one scan, step by step.
- **[How-to guides](#how-to-guides):** you have a real dataset and a specific task.
- **[Reference](#reference):** you need an exact fact, such as an option, an output filename, or an error message.
- **[Explanation](#explanation):** you want to understand what the pipeline does and why.

If anything here disagrees with the [synthstrip_N3 README](https://github.com/CoBrALab/synthstrip_N3), the README is correct.

---

## Tutorial: process your first scan

In this tutorial, we will process one T1w scan on Trillium and look at the results. Along the way, we will use the `cobralab` module, `qbatch`, and the QC images that the pipeline makes.

**Before you start, you need:**

- a working Trillium account (see [Getting started on Trillium](https://github.com/CoBrALab/documentation/wiki/Getting-started-on-Trillium))
- one human T1w scan in NIfTI format (`.nii.gz`) that you are allowed to use

### Step 1: Make a practice folder

First, make a practice folder in your scratch space, and copy your scan into it:

```bash
mkdir -p ~/links/scratch/synthstrip_practice/inputs ~/links/scratch/synthstrip_practice/preprocessed
cd ~/links/scratch/synthstrip_practice
cp /path/to/your/scan.nii.gz inputs/sub-01_T1w.nii.gz
```

Replace `/path/to/your/scan.nii.gz` with the path to your scan. Now list the folder:

```bash
ls inputs
```

The command prints `sub-01_T1w.nii.gz`. We use this name for the rest of the tutorial.

### Step 2: Load the software

Load the lab's software module, and check that the pipeline is available:

```bash
module load cobralab
synthstrip_N3.sh --help
```

The second command prints the usage text. The first line is:

```
synthstrip_N3 Human T1w Preprocessing
```

Notice the two arguments at the end of the usage line: `<input> <output>`. Every run of the pipeline needs these two paths.

### Step 3: Write a joblist

On Trillium, we do not run the pipeline directly. We write the command into a file called a joblist, and `qbatch` sends it to the cluster.

```bash
echo synthstrip_N3.sh inputs/sub-01_T1w.nii.gz preprocessed/sub-01_T1w.nii.gz > joblist.txt
cat joblist.txt
```

The file has one line, which is the command for our one scan. Notice that the output name ends in `.nii.gz`. This extension tells the pipeline to write NIfTI files.

### Step 4: Submit the job

Submit the joblist:

<!-- TODO: confirm walltime with timed test runs on Trillium -->

```bash
qbatch -w 30:00 joblist.txt
```

The command prints a line similar to `Submitted batch job 123456`. Now check the job:

```bash
squeue -u $USER
```

You see your job in the list. Run `squeue -u $USER` again every few minutes. When your job is no longer in the list, it has finished. The job log is in the `logs/` folder.

### Step 5: Look at the outputs

List the output folder:

```bash
ls preprocessed
```

The command prints 13 files:

```
sub-01_T1w.nii.gz
sub-01_desc-biasCorrection_qc.jpg
sub-01_desc-denoised_T1w.nii.gz
sub-01_desc-maskClassified_qc.jpg
sub-01_desc-registration_qc.jpg
sub-01_dseg.nii.gz
sub-01_dseg.tsv
sub-01_from-T1w_to-model_0GenericAffine.mat
sub-01_from-T1w_to-model_1InverseWarp.nii.gz
sub-01_from-T1w_to-model_1Warp.nii.gz
sub-01_label-brainnocsf_mask.nii.gz
sub-01_label-brainwithcsf_mask.nii.gz
sub-01_qc.webp
```

Notice that only the main image keeps `_T1w` in its name. All the other files start with `sub-01_`. If `preprocessed` is empty, open the log in `logs/` and find the error in the [error messages table](#error-messages).

### Step 6: Look at the QC image

Open the animated QC image with the lab's QC tool:

<!-- TODO: confirm how lab members get a graphical session for PyQC on Trillium -->

```bash
module load PyQC
PyQC.py preprocessed/sub-01_qc.webp
```

A window opens and shows the image. The image changes between three views:

1. The original scan and the corrected scan. Notice that the brightness of the corrected scan is more even.
2. The brain mask and the tissue classes. Check that the mask covers the brain and not the skull.
3. An outline of the MNI brain on top of your scan. Check that the outline follows your scan's brain.

You have processed a scan with synthstrip_N3, and you have checked its quality. To process a full dataset, see [How to process a whole dataset](#how-to-process-a-whole-dataset). To learn what the pipeline did to your scan, see [About synthstrip_N3](#about-synthstrip_n3).

---

## How-to guides

### How to process a whole dataset

This guide shows how to process all the T1w scans in a dataset on Trillium.

**Before you start:**

- Do the [tutorial](#tutorial-process-your-first-scan) once if you have not run synthstrip_N3 before.
- Work in your scratch space (`~/links/scratch`). Do not run the pipeline on a login node.
- Choose one output format for the project. This guide uses NIfTI (`.nii.gz`), which the lab's DBM pipeline uses. If your next step is MAGeT or another MINC tool, use `.mnc`. See [About output formats](#about-output-formats).

1. Load the software:

   ```bash
   module load cobralab
   ```

2. Make the output folder. The pipeline does not make it.

   ```bash
   mkdir -p preprocessed
   ```

3. Write the joblist.

   If your data is BIDS (for example `rawdata/sub-01/ses-1/anat/sub-01_ses-1_T1w.nii.gz`), run:

   ```bash
   for file in rawdata/sub-*/ses-*/anat/*_T1w.nii.gz; do
       echo synthstrip_N3.sh "$file" "preprocessed/$(basename "$file")"
   done > joblist.txt
   ```

   If your BIDS dataset has no sessions, use `rawdata/sub-*/anat/*_T1w.nii.gz` in the `for` line.

   If your data is a flat folder of scans (for example `inputs/sub-01.nii.gz`), run:

   ```bash
   for file in inputs/*.nii.gz; do
       echo synthstrip_N3.sh "$file" "preprocessed/$(basename "$file")"
   done > joblist.txt
   ```

   If the scans in the flat folder are `.mnc` files, use `inputs/*.mnc` in the `for` line, and use `"preprocessed/$(basename "$file" .mnc).nii.gz"` as the output.

4. Check the joblist:

   ```bash
   wc -l joblist.txt
   head -3 joblist.txt
   ```

   The line count must equal your number of scans. Each line must have an input path and an output path that ends in `.nii.gz`.

5. Test the first 3 scans:

   <!-- TODO: confirm -w and -c with timed test runs on Trillium -->

   ```bash
   head -3 joblist.txt > joblist_test.txt
   qbatch -w 30:00 -c 8 joblist_test.txt
   ```

   When the jobs finish, check that each scan has its 13 output files. Then [check the quality](#how-to-check-the-quality-of-your-outputs) of the 3 scans.

6. Submit the remaining scans:

   ```bash
   tail -n +4 joblist.txt > joblist_rest.txt
   qbatch -w 30:00 -c 8 joblist_rest.txt
   ```

7. When all jobs finish, count the finished scans:

   ```bash
   ls preprocessed/*_from-T1w_to-model_1InverseWarp.nii.gz | wc -l
   ```

   The count must equal your number of scans. If it is smaller, see [How to rerun unfinished scans](#how-to-rerun-unfinished-scans).

### How to check the quality of your outputs

This guide shows how to rate the QC images of every scan and record which scans to exclude.

1. Load the QC tool, and open all the animated QC images:

   ```bash
   module load PyQC
   PyQC.py preprocessed/*_qc.webp
   ```

2. For each scan, give two ratings on the lab's scale (1 = good, 2 = passable, 3 = fail). PyQC has two rating cells in each row:
   - In the first cell, rate the raw image quality (for example, motion).
   - In the second cell, rate how well the preprocessing worked.

3. Save the ratings file with your project.

4. Exclude each scan that fails. Do not change `--prior-config` or other options to fix a failed scan, unless someone in the lab tells you to.

For what to look for in each view, see [QC of Human Preprocessing](https://github.com/CoBrALab/documentation/wiki/Best-Practices-for-Standardized-Quality-Control-%28QC%29-and-Quality-Assurance-%28QA%29#qc-of-human-preprocessing) and the [Motion Quality Control (QC) Manual](https://github.com/CoBrALab/documentation/wiki/Motion-Quality-Control-%28QC%29-Manual).

### How to rerun unfinished scans

This guide shows how to find the scans that did not finish and process them again. Use it when a job ran out of walltime, or when you see `File ... already exists and --clobber not specified!`.

1. Write a joblist that has only the unfinished scans. For a BIDS dataset, run:

   ```bash
   for file in rawdata/sub-*/ses-*/anat/*_T1w.nii.gz; do
       name=$(basename "$file" _T1w.nii.gz)     # e.g. sub-01_ses-1
       last_output=preprocessed/${name}_from-T1w_to-model_1InverseWarp.nii.gz

       # If the last file the script writes is missing, this scan didn't finish
       if [ ! -e "$last_output" ]; then
           echo synthstrip_N3.sh --clobber "$file" "preprocessed/${name}_T1w.nii.gz"
       fi
   done > joblist_rerun.txt
   ```

   For a flat folder, change the `for` line to match your inputs. If you used `--lsq6-resample-type`, use `_space-LSQ6_dseg.nii.gz` as the last output instead, because the pipeline writes it last.

2. Check the joblist. Each line must contain `--clobber`.

   ```bash
   cat joblist_rerun.txt
   ```

3. Submit the joblist with a longer walltime. Scans that failed once are often the slow ones.

   <!-- TODO: confirm rerun walltime with timed test runs on Trillium -->

   ```bash
   qbatch -w 1:00:00 -c 8 joblist_rerun.txt
   ```

For why a scan can be left half-written, see [About unfinished scans](#about-unfinished-scans).

### How to prepare inputs for DBM

This guide shows how to make the input list for the lab's DBM pipeline, [optimized_antsMultivariateTemplateConstruction](https://github.com/CoBrALab/optimized_antsMultivariateTemplateConstruction).

1. Make sure that all scans finished and that you [checked their quality](#how-to-check-the-quality-of-your-outputs).

2. Write the list of denoised images. The lab uses the denoised images for DBM.

   ```bash
   ls preprocessed/*_desc-denoised_T1w.nii.gz > inputs.txt
   ```

3. Open `inputs.txt`, and delete the line for each scan that failed QC.

4. Give `inputs.txt` to `modelbuild.sh`. See the DBM repository for the next steps.

---

## Reference

### Command

```
synthstrip_N3.sh [options] <input> <output>
```

| Argument | Description |
| --- | --- |
| `<input>` | The input T1w scan: `.mnc`, `.nii`, or `.nii.gz`. |
| `<output>` | The main output image. Its extension sets the format of all image outputs: `.mnc`, `.nii`, or `.nii.gz`. The pipeline writes all other outputs in the same folder. |

The `cobralab` module provides `synthstrip_N3.sh`.

Output naming rules:

- The pipeline names secondary outputs from the output name, without its extension. It removes a trailing `_T1w` (or `_t1w`) from that name. For example, `sub-01_T1w.nii.gz` gives `sub-01_dseg.nii.gz`.
- If the output name has no extension, the pipeline writes MINC. It writes the main image with no extension, and it writes the secondary outputs with `.mnc`.
- Any other extension causes an error.
- The pipeline does not make the output folder.

### Options

| Option | Default | Description |
| --- | --- | --- |
| `--prior-config <file>` | `mni_icbm152_nlin_sym_09c.cfg` | Model and priors. A path to a `.cfg` file, or the name of a file in the repository's `configs/` folder. See [Bundled prior configs](#bundled-prior-configs). |
| `--lsq6-resample-type <type>` | `none` | Also write rigid (LSQ6) outputs in MNI ICBM 2009c space. `coordinates`, `none`, or an isotropic resolution in mm. |
| `-c`, `--clobber` | off | Overwrite outputs that exist. |
| `-v`, `--verbose` | off | Print the commands that the pipeline runs. |
| `-d`, `--debug` | off | Print internal logic, and keep the temporary files. |
| `-h`, `--help` | | Print the usage text. |
| `--distance <mm>` | `400` | Initial distance for the bias correction. |
| `--levels <n>` | `4` | Levels of correction. The distance halves at each level. |
| `--cycles <n>` | `3` | Cycles of correction at each level. |
| `--iters <n>` | `50` | Iterations of correction in each cycle. |
| `--lambda <value>` | `2.0e-6` | Spline regularization. |
| `--fwhm <value>` | `0.1` | Smoothing FWHM of the intensity histogram. |
| `--stop <value>` | `0.00001` | Stopping criterion for N3. |
| `--isostep <mm>` | `4` | Isotropic resampling resolution for N3. |

The last eight options tune the bias correction. The lab uses the defaults.

### Output files

The table uses the output name `preprocessed/sub-01_T1w.nii.gz` (NIfTI) or `preprocessed/sub-01_T1w.mnc` (MINC).

| Output | NIfTI name | MINC name |
| --- | --- | --- |
| Bias-corrected, standardized T1w | `sub-01_T1w.nii.gz` | `sub-01_T1w.mnc` |
| Denoised T1w | `sub-01_desc-denoised_T1w.nii.gz` | `sub-01_desc-denoised_T1w.mnc` |
| Brain mask with CSF | `sub-01_label-brainwithcsf_mask.nii.gz` | `sub-01_label-brainwithcsf_mask.mnc` |
| Brain mask without CSF | `sub-01_label-brainnocsf_mask.nii.gz` | `sub-01_label-brainnocsf_mask.mnc` |
| Tissue segmentation | `sub-01_dseg.nii.gz` | `sub-01_dseg.mnc` |
| Segmentation label table | `sub-01_dseg.tsv` | `sub-01_dseg.tsv` |
| Affine transform to model | `sub-01_from-T1w_to-model_0GenericAffine.mat` | `sub-01_from-T1w_to-model_desc-affine.xfm` |
| Non-linear transform to model | `sub-01_from-T1w_to-model_1Warp.nii.gz` | `sub-01_from-T1w_to-model_desc-nonlinear.xfm` + `_grid0.mnc` |
| Non-linear transform from model | `sub-01_from-T1w_to-model_1InverseWarp.nii.gz` | `sub-01_from-model_to-T1w_desc-nonlinear.xfm` + `_grid0.mnc` |
| QC: bias correction | `sub-01_desc-biasCorrection_qc.jpg` | same |
| QC: mask and classification | `sub-01_desc-maskClassified_qc.jpg` | same |
| QC: registration | `sub-01_desc-registration_qc.jpg` | same |
| QC: animation of the three QC images | `sub-01_qc.webp` | same |

The pipeline writes `_qc.webp` only if `img2webp` is available.

With `--lsq6-resample-type` set to a value other than `none`, the pipeline also writes `_space-LSQ6_T1w`, `_space-LSQ6_label-brainwithcsf_mask`, `_space-LSQ6_label-brainnocsf_mask`, `_space-LSQ6_dseg`, and a rigid transform (`_from-T1w_to-LSQ6_0GenericAffine.mat` for NIfTI, `_from-T1w_to-LSQ6_desc-rigid.xfm` for MINC).

### Segmentation labels

| Value in `_dseg` | Tissue | BIDS mapping |
| --- | --- | --- |
| 1 | Cerebrospinal fluid (CSF) | 3 |
| 2 | Gray matter (GM) | 1 |
| 3 | White matter (WM) | 2 |
| 4 | Subcortical gray matter (SGM) | 9 |

Label 4 is present only with a prior config that defines `DEEPGMPRIOR`. Of the bundled configs, only `mni_icbm152_nlin_sym_09b_allen.cfg` and `mni_icbm152_nlin_sym_09c_allen.cfg` define it.

### Bundled prior configs

Give one of these names to `--prior-config`.

| Group | Configs |
| --- | --- |
| MNI ICBM 152 (adult) | `mni_icbm152_nlin_sym_09c.cfg` (default), `mni_icbm152_nlin_sym_09a.cfg`, `mni_icbm152_nlin_asym_09a.cfg`, `mni_icbm152_nlin_asym_09c.cfg`, `mni_icbm152_nlin_sym_09b_allen.cfg`, `mni_icbm152_nlin_sym_09c_allen.cfg` |
| Other MNI adult | `mni_adni.cfg`, `mni_colin27_2008.cfg`, `mni_pd.cfg` |
| NIHPD paediatric, symmetric | `mni_nihpd_sym_all_04.5-08.5_sym.cfg`, `mni_nihpd_sym_all_04.5-18.5_sym.cfg`, `mni_nihpd_sym_all_07.0-11.0_sym.cfg`, `mni_nihpd_sym_all_07.5-13.5_sym.cfg`, `mni_nihpd_sym_all_10.0-14.0_sym.cfg`, `mni_nihpd_sym_all_13.0-18.5_sym.cfg` |
| NIHPD paediatric, asymmetric | `mni_nihpd_asym_all_04.5-08.5_asym.cfg`, `mni_nihpd_asym_all_04.5-18.5_asym.cfg`, `mni_nihpd_asym_all_07.0-11.0_asym.cfg`, `mni_nihpd_asym_all_07.5-13.5_asym.cfg`, `mni_nihpd_asym_all_10.0-14.0_asym.cfg`, `mni_nihpd_asym_all_13.0-18.5_asym.cfg` |
| ANTs-style | `ants_IXI.cfg`, `ants_KirbyMultiModal.cfg`, `ants_NKI.cfg`, `ants_NKI10AndUnder.cfg`, `ants_oasis.cfg` |

The NIHPD age ranges are in years. The README states that the ANTs-style priors are available on request.

A custom config file must define these variables: `REGISTRATIONMODEL`, `REGISTRATIONBRAINMASK`, `WMPRIOR`, `GMPRIOR`, and `CSFPRIOR`. If the template is not in MNI space, it must also define `MNI_XFM`. See [Adding your own priors](https://github.com/CoBrALab/synthstrip_N3#adding-your-own-priors).

### Lab qbatch settings

<!-- TODO: confirm with timed test runs on Trillium -->

| Setting | Value | Meaning |
| --- | --- | --- |
| `-w` | `30:00` | Walltime of each job: 30 minutes. |
| `-c` | `8` | Scans in each job. Trillium gives each job a full node. The scans in a job run in parallel. |
| Logs | `logs/slurm-*.out` | `qbatch` writes the job logs in `logs/` in the folder that you submit from. |

### Error messages

| Message | Cause | Fix |
| --- | --- | --- |
| `synthstrip_N3.sh: command not found` | The `cobralab` module is not loaded. | Run `module load cobralab`. |
| `CANCELLED ... DUE TO TIME LIMIT` (in `logs/slurm-*.out`) | The job used all its walltime. | [Rerun the unfinished scans](#how-to-rerun-unfinished-scans) with a longer `-w`. |
| `File ... already exists and --clobber not specified!` | The scan has outputs from an earlier run, which can be complete or incomplete. | [Rerun the unfinished scans](#how-to-rerun-unfinished-scans). |
| `Output '...' must be a .mnc, .nii, or .nii.gz file (or an extensionless name)` | The output name has an incorrect extension. | Correct the extension in the joblist. |
| `<name> not found` | The value of `--prior-config` is not a file or a bundled config name. | Correct the config name. See [Bundled prior configs](#bundled-prior-configs). |

---

## Explanation

### About synthstrip_N3

An MRI scanner does not record the same tissue with the same brightness everywhere in the image. A smooth variation in brightness, called the **bias field** or intensity inhomogeneity, comes from the scanner hardware, not from the anatomy. Because of the bias field, white matter at the top of the head can be brighter than white matter at the bottom. Registration, tissue segmentation, and any analysis of intensity can all give incorrect results if the bias field stays in the image.

synthstrip_N3 removes the bias field with a multi-scale version of N3 (`nu_correct`), which works similarly to N4. It does not correct the image in one pass. It corrects the image, classifies the brain tissue into GM, WM, and CSF, and then uses that classification to improve the next correction. It does this again at smaller and smaller spatial scales. The tissue classes help because, inside one tissue, the only remaining variation in brightness should be the bias field.

To classify the tissue, the pipeline must know where the brain is and how the scan aligns with a template. It removes the skull with [SynthStrip](https://surfer.nmr.mgh.harvard.edu/docs/synthstrip/), which gives the pipeline its name. It also registers the scan to the MNI ICBM 152 2009c model, or to the model in the prior config. The brain masks, the tissue segmentation, and the transforms are therefore by-products of the correction. The pipeline saves them because they are useful for later analyses.

The pipeline also standardizes every scan, so that scans from different sites and scanners look similar. It rescales intensities to 0–65535, centres them at 32767, and trims the top and bottom 0.1% of the histogram. It crops or pads the field of view to match the MNI model, and it sets everything outside the head to 0.

### About output formats

The extension of the output name sets the format of every image output. The pipeline does the registration in that format: ITK transforms for NIfTI, and MINC `.xfm` transforms for MINC. The README explains why: conversion of the non-linear MINC grid to an ITK warp hits a bug in the reader.

Because of this, a `.mnc` run and a `.nii.gz` run of the same scan are two different registrations. According to the README, their transforms differ by about 0.04 mm. This difference is small, but it is real. If a project mixes the two formats, scans get slightly different processing for a reason that has no relation to the data. Choose one format for a project and use it for every scan.

The correct format depends on the next step. The lab's DBM pipeline is based on ANTs and works in NIfTI, so most lab projects use `.nii.gz`. MAGeT and the older MINC tools expect `.mnc`.

### About unfinished scans

A job can stop before a scan finishes, for example when it uses all its walltime. The pipeline does most of its work in a temporary folder. It writes the final files at the end, in this order:

1. the QC images
2. the main image and the denoised image
3. the brain masks, the segmentation, and the label table
4. the transforms, with the inverse non-linear transform last
5. the LSQ6 outputs, if `--lsq6-resample-type` is set

The final writes take seconds and a full run takes minutes, so a job rarely stops during them. When it does, the scan has some outputs but not all. It can look complete, because the QC images and the denoised image exist.

By default, the pipeline does not overwrite outputs that exist. This protects finished results if you submit the same joblist again. But it also means that a half-written scan fails at once when you submit it again. For this reason, the [rerun guide](#how-to-rerun-unfinished-scans) uses the last output to find unfinished scans, and it reruns only those scans with `--clobber`.
