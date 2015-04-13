Neurodebian is a debian based source for neuroscience packages.

In addition to providing packages for Debian and Ubuntu, they also provide a VM (virtual machine) pre-configured to work with their sources.

To download the Neurodebian VM, go to http://neuro.debian.net/debian/vm/ and download the latest i386 or amd64(preferred) OVA file (currently ``NeuroDebian_7.8.0_amd64.ova``).

After downloading the file, follow the install instructions at http://neuro.debian.net/vm.html to install the virtual machine program as well as import the virtual machine package.

Finally, after following the install wizard, open a terminal and run the following commands:
```
> wget https://raw.githubusercontent.com/CobraLab/documentation/master/minc-install.sh
> bash minc-install.sh
```

Then close and re-open your terminal and you should now have access to all minc-toolkit tools.