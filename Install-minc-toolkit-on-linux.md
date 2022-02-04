Select the package associated to the right linux distribution for minc-toolkit-1.9.18 http://packages.bic.mni.mcgill.ca/minc-toolkit/Debian/, I'm giving an example with Ubuntu 18.04:
```
curl -L --output minc-toolkit-1.9.18.deb http://packages.bic.mni.mcgill.ca/minc-toolkit/Debian/minc-toolkit-1.9.18-20200813-Ubuntu_18.04-x86_64.deb
gdebi -n minc-toolkit-1.9.18.deb
```

You then need to fix the proper environment variables to have access to the software functions. Create a new file:
```
nano /etc/profile.d/98minc.sh
```
and then write into it the following:
```
# minc-toolkit configuration parameters for 1.9.18-20200813
export MINC_TOOLKIT=/opt/minc/1.9.18
export MINC_TOOLKIT_VERSION="1.9.18-20200813"
export PATH=${MINC_TOOLKIT}/bin:${MINC_TOOLKIT}/pipeline:${PATH}
export PERL5LIB=${MINC_TOOLKIT}/perl:${MINC_TOOLKIT}/pipeline${PERL5LIB:+:$PERL5LIB}
export LD_LIBRARY_PATH=${MINC_TOOLKIT}/lib:${MINC_TOOLKIT}/lib/InsightToolkit${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
export MNI_DATAPATH=${MINC_TOOLKIT}/../share:${MINC_TOOLKIT}/share
export MINC_FORCE_V2=1
export MINC_COMPRESS=4
export VOLUME_CACHE_THRESHOLD=-1
export MANPATH=${MINC_TOOLKIT}/man${MANPATH:+:$MANPATH}
# integrated ANTs tools
#export ANTSPATH=${MINC_TOOLKIT}/bin
```

Test your installation by typing 
```
Display
```
it should open the display window.