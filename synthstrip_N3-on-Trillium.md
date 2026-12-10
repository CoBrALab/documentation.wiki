# synthstrip_N3 on Trillium

## What is synthstrip_N3?

[`synthstrip_N3`](https://github.com/CoBrALab/synthstrip_N3) is the lab's preprocessing pipeline for **human T1-weighted MRI**. Its main job is to correct **intensity inhomogeneity** (the "bias field"), which is the smooth brightness variation across an image caused by the scanner rather than by anatomy. If you don't remove it, the same tissue can look brighter in one part of the brain than another, and that throws off registration, segmentation and any intensity-based analysis.

The correction is based on N3 (`nu_correct`) and uses a multi-scale approach similar to N4. It alternates between correcting the image and classifying brain tissue (GM/WM/CSF), and each tissue classification is used to refine the next round of correction. Brain extraction is done with [SynthStrip](https://surfer.nmr.mgh.harvard.edu/docs/synthstrip/), which is where the name comes from.

The pipeline also standardizes every image:

- intensities are rescaled to 0–65535 and centred at 32767, with the top and bottom 0.1% of the histogram trimmed
- the field of view is cropped/padded to match the MNI ICBM model
- everything outside the head is set to 0

## What is it for?

Run it as the **first step on raw T1w scans**, before downstream analyses (e.g. DBM or model building). Along the way it also produces several outputs that are useful on their own:

- a bias-corrected, intensity-standardized T1w image (the main output)
- a denoised version of that image (adaptive non-local means)
- brain masks, with and without CSF
- a tissue segmentation (CSF / GM / WM, plus subcortical GM when the prior config includes it)
- affine and non-linear transforms to model space (MNI ICBM 152 2009c by default) and back
- QC images

Inputs can be MINC (`.mnc`) or NIfTI (`.nii`/`.nii.gz`).

## Setup

If you haven't used Trillium before, start with [Getting started on Trillium](https://github.com/CoBrALab/documentation/wiki/Getting-started-on-Trillium).

The `cobralab` module provides `synthstrip_N3.sh`, its dependencies and the default priors:

```bash
module load cobralab
```

Work from your scratch directory (`~/links/scratch`), not home, and don't run the pipeline directly on a login node. Submit it as a job (see below).

## Running on Trillium with qbatch

### 1. Build the joblist

Each line of `joblist.txt` processes one scan. The **extension of the output name sets the output format** (`.mnc`, `.nii` or `.nii.gz`), and the same basename is used for all the secondary outputs.

```bash
mkdir -p preprocessed        # the script does not create the output folder
rm -f joblist.txt            # avoid appending duplicate jobs on re-runs

for file in inputs/*.mnc inputs/*.nii inputs/*.nii.gz; do
    [[ -e $file ]] || continue
    name=$(basename "$file")
    name=${name%.gz}; name=${name%.nii}; name=${name%.mnc}
    echo synthstrip_N3.sh "$file" "preprocessed/${name}.mnc" >> joblist.txt
done
```

Use `preprocessed/${name}.nii.gz` instead if you want NIfTI outputs.

> **Always include an extension on the output.** If you leave it off, the script falls back to MINC but writes the main image under the bare name with no `.mnc`, while the secondary outputs get `.mnc`.

### 2. Submit

```bash
module load cobralab
qbatch -w 30:00 -c 8 joblist.txt
```

- `-c 8` puts 8 scans in each job. Trillium schedules whole nodes, and the scans in a job run in parallel on that node.
- `-w 30:00` sets the walltime for each job to 30 minutes.

For a new or unusual dataset (high resolution, large FOV, etc.), **test a few subjects first** and check that they finish within the walltime before you submit everything.

### Re-running failed subjects

By default the script refuses to overwrite existing outputs, so finished subjects will exit with an error if you resubmit the whole joblist. You can either build a joblist with only the missing subjects, or add `--clobber` to force everything to be redone.

## Outputs

For an output named `preprocessed/sub-01.mnc` you get:

| File | What it is |
| --- | --- |
| `sub-01.mnc` | Bias-corrected, intensity-standardized T1w (main output) |
| `sub-01_desc-denoised_T1w.mnc` | Denoised version of the above |
| `sub-01_label-brainnocsf_mask.mnc` | Brain mask without CSF |
| `sub-01_label-brainwithcsf_mask.mnc` | Brain mask including CSF |
| `sub-01_dseg.mnc` / `sub-01_dseg.tsv` | Tissue segmentation and its BIDS label table (1=CSF, 2=GM, 3=WM, 4=subcortical GM if available) |
| `sub-01_from-T1w_to-model_desc-affine.xfm` | Affine transform to model space |
| `sub-01_from-T1w_to-model_desc-nonlinear.xfm` (+ `_grid0.mnc`) | Non-linear transform to model space |
| `sub-01_from-model_to-T1w_desc-nonlinear.xfm` (+ `_grid0.mnc`) | Inverse non-linear transform |
| `sub-01_desc-*_qc.jpg`, `sub-01_qc.webp` | QC images |

If the output name ends in `_T1w` (BIDS style, e.g. `sub-01_T1w.mnc`), that suffix is dropped from the secondary outputs (`sub-01_dseg.mnc`, etc.).

With NIfTI outputs, the volumes are `.nii`/`.nii.gz` and the transforms are ITK-style instead (a `.mat` affine plus `Warp`/`InverseWarp` `.nii.gz` fields). A `.mnc` run and a `.nii.gz` run of the same subject are separate registrations, so their transforms differ very slightly. Use one format per project.

## Quality control

**Look at the QC images for every subject.** Each subject gets three static images and one animated one:

- `_desc-biasCorrection_qc.jpg`: original vs. bias-corrected image. Check that the brightness is even across the brain afterwards.
- `_desc-maskClassified_qc.jpg`: brain mask and tissue classification. Check that the mask doesn't cut off brain or include skull/dura, and that GM/WM/CSF look sensible.
- `_desc-registration_qc.jpg`: the MNI outline over the subject after affine and non-linear registration. Check that the outline follows the brain.
- `_qc.webp`: an animated version that combines all of the above.

Examples of good output are in the [repository README](https://github.com/CoBrALab/synthstrip_N3#quality-control-outputs).

## Useful options

```
--prior-config <file>   Model/priors to use (default: mni_icbm152_nlin_sym_09c.cfg)
-c, --clobber           Overwrite existing outputs
-v, --verbose           Print the commands being run
-d, --debug             Keep temporary files and print internal logic (for troubleshooting)
```

`--prior-config` takes either a path to your own `.cfg` file or the name of one bundled in the repo's [`configs/`](https://github.com/CoBrALab/synthstrip_N3/tree/master/configs) folder. For example, the `mni_nihpd_*` configs are age-specific paediatric templates (4.5–18.5 years) and may suit child data better than the adult default. See the README for [how to write your own config](https://github.com/CoBrALab/synthstrip_N3#adding-your-own-priors).

Run `synthstrip_N3.sh --help` for the full list, including the bias-correction tuning parameters. You normally won't need to change those.

## More information

- Source code and full documentation: https://github.com/CoBrALab/synthstrip_N3
- Container images (for running outside Trillium): `ghcr.io/cobralab/synthstrip_n3`
