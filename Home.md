# Install python (from anaconda)

- Goto https://www.anaconda.com/download/?lang=en-us
- Download Python 3.6

# Create environment
## Using Anaconda Navigator (might need to run as administrator)
- Environments > Create (in lower left) > Py2
- In the selector, change from "Installed" to "All":
  * search the package name
  * check the box on the left of the target package if it's not checked already
  * in lower right, click apply after selecting each package
- Repeat this process for the following packages: scipy, numpy, jupyter, and matplotlib
- When the prompt pops up, click apply again to download the packages
- From Home > Jupyter > launch
  * Because there is a webserver running (by default at port: http://localhost:8888/), you can use whichever web browser you prefer

## Using Command Line
- If using Windows, launch the Anaconda prompt to start the jupyter notebook
- Otherwise, open the command prompt/terminal and follow the following steps (referencing the tutorial here: http://uoa-eresearch.github.io/eresearch-cookbook/recipe/2014/11/20/conda/)
  * `conda -V` will display the version if Anaconda is installed
  * `conda update conda` (may have to run `sudo conda update conda`)
  * Creating a virtual env: `conda create -n Py2 python=2.7.14 anaconda` and press `y` to continue (this may take a couple minutes- took me something like 20 minutes, don't need sudo)
  * Once installed: `source activate Py2`
  * To install packages: `conda install -n Py2 scipy numpy jupyter matplotlib` and then press `y` to continue

# Git
- If using Anaconda to run these examples, you will need to use git: https://git-scm.com/downloads
- After installing git, change directories to the desired target and run: `git clone https://github.com/M6ASP/getting-started.git`
> If using git for the first time with GitHub, run `git config  --global user.email "[email]"` and `git config --global user.name "[Full Name]"`. To check the information you've entered, you can run `git config -l`
- To check the status of the files: `git status` 
