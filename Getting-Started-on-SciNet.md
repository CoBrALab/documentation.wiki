## Setup the COBRA lab software modules

SciNet has an extensive (library of software)[http://wiki.scinethpc.ca/wiki/index.php/Software_and_Libraries] you should learn how to navigate. The use a piece of software called `environment-modules` to manage it all, and there is a great write up on their wiki on how to use it.

The COBRA lab has its own set of software you can use through the same "modules" system. Here's how you can get access to it: 

0. If you don't have a favourite file editor, load "nano" by running the following command: 

   ```sh
   module load nano
   ```

1. Edit the `.bashrc` in your home folder (e.g. `nano ~/.bashrc`) and add the following line at the bottom:

    ```
    module load /project/m/mchakrav/quarantine/modules/quarantine
    ```

2. When you log in again (or run `source ~/.bashrc`) you will be able to see quarantined modules with the command: 

    ```
    module avail
    ```

    You will be able to load a module using `module load <modulename>`, e.g. `module load minc-toolkit/1.0.01`

3. You can use the command `module initadd <modulename>` to add a module to your `.bashrc` file so that it is always loaded. 

## Managing jobs on Scinet

To cancel all of your jobs on Scinet:

    ```
    for job in $(qstat | cut -f 1 -d " "); do qdel $job; done
    ```