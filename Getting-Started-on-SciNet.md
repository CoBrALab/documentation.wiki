## Setup the COBRA lab software modules

SciNet has an extensive (library of software)[http://wiki.scinethpc.ca/wiki/index.php/Software_and_Libraries] you should learn how to navigate. The use a piece of software called `environment-modules` to manage it all, and there is a great write up on their wiki on how to use it.

The CoBrA lab has its own set of software you can use through the same "modules" system. Here's how you can get access to it: 

1. ``cp /project/m/mchakrav/bashrc-template ~/.bashrc``
2. ``source ~/.bashrc``

Now CoBrALab modules are available for your account on SciNet.

## Managing jobs on Scinet

To cancel all of your jobs on Scinet:

```
for job in $(qstat | cut -f 1 -d " "); do qdel $job; done
```