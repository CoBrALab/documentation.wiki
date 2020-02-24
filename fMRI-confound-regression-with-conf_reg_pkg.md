After processing fMRI images with RABIES, the confound regression step can be accomplished with a subsequent python package https://github.com/Gab-D-G/conf_reg_pkg.
<br/>
To install the software:
```bash
#go to the desired directory to install the package
git clone https://github.com/Gab-D-G/conf_reg_pkg
cd conf_reg_pkg
bash install.sh
#assuming you have RABIES installed
source activate rabies
confound_regression.py --help
```
The help message should show up with the instructions and options to apply a confound regression.