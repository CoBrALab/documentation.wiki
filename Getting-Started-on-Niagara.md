## Setup the COBRA lab software modules

Niagara has an extensive [library of software](https://docs.computecanada.ca/wiki/Niagara_Quickstart) you should learn how to navigate. The use a piece of software called `environment-modules` to manage it all, and there is a great write up on their wiki on how to use it.

The CoBrA lab has its own set of software you can use through the same "modules" system. Here's how you can get access to it: 

1. ``cp /project/m/mchakrav/bashrc-template ~/.bashrc``
You may get a warning that you are overwriting a file, this is okay and expected, select yes.
2. ``source ~/.bashrc``
3. ``ln -s $SCRATCH ~/scratch``

Now CoBrALab modules are available for your account on Niagara. **Note that you only need to do the above steps once**, after that you should have access to the modules immediately after logging in.