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

## Using Command Line (might need to run sudo)

