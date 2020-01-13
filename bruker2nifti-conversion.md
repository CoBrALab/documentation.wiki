Install bruker2nifti on conda environment from https://github.com/SebastianoF/bruker2nifti:

1. create a new conda environment: conda create -n test_bruker2nifti python=3.7
2. activate environment: source activate bruker2nifti
3. install dependencies: conda install setuptools>=30.1.0 numpy>=1.12.1 nibabel>=2.1.0
4. install bruker2nifti: pip install bruker2nifti

Example command call: bruker2nifti -i raw_data/20190807_MCH_MFC_054.UE1 -o raw_nii -qform_code 1 -sform_code 2 -correct_slope -correct_offset -verbose 1 -sample_upside_down -frame_body_as_frame_head
