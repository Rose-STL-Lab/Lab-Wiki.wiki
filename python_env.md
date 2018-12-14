# Setting Up a Python Environment

Sharing and developing code is much easier using virtual environments. 
For more motivation on using environments, check out 
[https://medium.freecodecamp.org/why-you-need-python-environments-and-how-to-manage-them-with-conda-85f155f4353c?](https://medium.freecodecamp.org/why-you-need-python-environments-and-how-to-manage-them-with-conda-85f155f4353c?)


An easy way to get your Python distribution and manage packages and environments is 
using [Continuum's Anaconda distribution](https://www.anaconda.com/). 

*Note: you can instead use **virtualenv** to manage virtual environments and **pip** to manage packages.
For more information, check out 
[https://www.sitepoint.com/virtual-environments-python-made-easy/](https://www.sitepoint.com/virtual-environments-python-made-easy/)
or
[https://medium.com/the-python-corner/using-virtual-environments-with-python-7166d3bfa218](https://medium.com/the-python-corner/using-virtual-environments-with-python-7166d3bfa218)*

## Installing the distribution
A light-weight version of Anaconda is available through [Miniconda](https://conda.io/miniconda.html).

To download the latest installer for Linux, run   
`wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh`

To install it, run   
`sh Miniconda3-latest-Linux-x86_64.sh`   
Make sure to answer `yes` when prompted to add the miniconda directory to your path in your `.bashrc`. 
To update your path, log out and back in or run `source ~/.bashrc`.

## Updating package manager
After intalling, run `conda update conda` to update the package manager, Conda.

## Using environments

### Creating environments
Create an environment for each project. Regardless of the version of Miniconda installed,
you can specify the version of Python for some environment when you create it:  
`conda create -n <myenv> python=3.6`  
(replace `<myenv>` with the name of your choice)

You can also specify packages and their versions for some environment at creation time:  
`conda create -n <myenv> python=3.4 scipy=0.15.0 astroid babel`

### Using environments
Once created, activate an environment with 
`source activate <myenv>`

While an environment is active, you can install more packages with 
`conda install <package>`

*Note: If you installed Miniconda in* `~/miniconda3`, *an evironment's Python interpreter can be found in*  
`miniconda3/envs/<myenv>/bin/python`  

*Note: if you are using the window manager [screen](https://linux.die.net/man/1/screen) and encounter 
problems with your environments, deactivate the environment before starting a screen session. 
Once in the screen session, activate the environment you want to use*

More information on managing environments can be found at 
[https://conda.io/docs/user-guide/tasks/manage-environments.html](https://conda.io/docs/user-guide/tasks/manage-environments.html)