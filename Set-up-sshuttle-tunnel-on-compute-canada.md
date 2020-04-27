To run a jupyter notebook on compute canada, you can install a miniconda environment with jupyter following the instructions on this page https://docs.computecanada.ca/wiki/Jupyter.

To open the jupyter notebook on your computer web browser, you'll need to establish a connection to the compute canada through a ssh tunnel, using sshuttle ('sshuttle --dns -Nr <username>@<cluster>.computecanada.ca')

If there is a connection error with sshuttle, it may have been blocked by your firewall. The connection should be enabled by running 'sudo ufw enable'.