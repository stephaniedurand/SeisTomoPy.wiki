## **Requirements**

SeisTomoPy is a Python software that can run on any version of Python from 2.6 to 3.6. However, we highly recommend to install Python 3.6, since Python 2.7 will be maintained until 1rst January 2020 only. You can download anaconda using this link: 
https://www.anaconda.com/download/#macos

SeisTomoPy has a number of dependencies listed below.
* gfortran : GNU Fortran (MacPorts gcc48 4.8.5 0) 4.8.5 • Python 2.7, 3.5, 3.6
* iPython 5.3.0
* matplotlib 2.0.2
* numpy 1.11.0
* obspy 1.0.1
* pyqt 5.6.0
* scipy 0.17.0

For installing the Python dependencies, please run :

conda install -c conda-forge matplotlib numpy obspy pyqt scipy pyqtgraph basemap

If there is any problem with the compilation of fortran source files, we recommend to install fortran using:
https://gcc.gnu.org/wiki/GFortranBinaries

## **Installation**

$ git clone  https://github.com/stephaniedurand/SeisTomoPy.git

$ cd SeisTomoPy

$ pip install -v -e .

This will install the package on your computer and it will create a directory SeisTomoPy_files in your home directory that should not be modified or removed for any reason, otherwise, the package won’t work.

It is possible to uninstall SeisTomoPy from anywhere on your computer with the command

$ pip uninstall SeisTomoPy