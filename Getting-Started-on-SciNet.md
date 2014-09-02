## Setup the COBRA lab software modules

SciNet has an extensive (library of software)[http://wiki.scinethpc.ca/wiki/index.php/Software_and_Libraries] you should learn how to navigate. The use a piece of software called `environment-modules` to manage it all, and there is a great write up on their wiki on how to use it.

The COBRA lab has its own set of software you can use through the same "modules" system. Here's how you can get access to it: 

0. If you don't have a favourite file editor, load "nano" by running the following command: 

   ```sh
   module load nano
   ```

1. Edit the `.bashrc` in your home folder (e.g. `nano ~/.bashrc`) and added the following lines at the bottom:

    ```
    module use -a /project/m/mchakrav/quarantine/modules
    ```
