Neurodebian is a debian based source for neuroscience packages.

In addition to providing packages for Debian and Ubuntu, they also provide a VM (virtual machine) pre-configured to work with their sources.

To download the Neurodebian VM, go to http://neuro.debian.net/debian/vm/ and download the latest i386 or amd64(preferred) OVA file (currently ``NeuroDebian_7.8.0_amd64.ova``).

After downloading the file, follow the install instructions at http://neuro.debian.net/vm.html to install the virtual machine program as well as import the virtual machine package.

When running the VM for the first time, it will ask to update to the latest packages, and then offer to install other neuroscience and scientific packages, you do not need to install anything at this point, but you are welcome to do so but checking off boxes as appropriate.

Finally, after finishing the install wizard, open a terminal and run the following commands:
```
> wget https://raw.githubusercontent.com/CobraLab/documentation/master/minc-install.sh
> bash minc-install.sh
```

This script will grab and install the latest stable minc-toolkit and all of its dependencies.

Then close and re-open your terminal and you should now have access to all minc-toolkit tools.