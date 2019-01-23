## **Requirements**

SeisTomoPy is a Python software that can run on any version of Python from 2.6 to 3.7. However, we highly recommend to install Python 3.7, since Python 2.7 will be maintained until 1rst January 2020 only. You can download anaconda using this link: 

https://www.anaconda.com/download/#macos

Please check that at the end of the installation of anaconda there is a ~/.bash_profile file that looks like:

`# added by Anaconda3 2018.12 installer`

`# >>> conda init >>>`

`# !! Contents within this block are managed by ’conda init’ !!`

`__conda_setup="$(CONDA_REPORT_ERRORS=false ’/Users/YOURNAME/anaconda3/bin/conda’`

`shell.bash hook 2> /dev/null)" if [ $-eq0];then?`

    `\eval "$__conda_setup"`

`else`

    `if [ -f "/Users/YOURNAME/anaconda3/etc/profile.d/conda.sh" ]; then`

        `. "/Users/YOURNAME/anaconda3/etc/profile.d/conda.sh"`

        `CONDA_CHANGEPS1=false conda activate base`

    `else`

        `\export PATH="/Users/YOURNAME/anaconda3/bin:$PATH"`

`fi fi`

`unset __conda_setup`

`# <<< conda init <<<`


SeisTomoPy has a number of dependencies listed below.

• gfortran : GNU Fortran (MacPorts gcc48 4.8.5 0) 4.8.5 

• Python 2.7, 3.5, 3.6, 3.7

• iPython 7.2.0

• matplotlib 3.0.2

• numpy 1.15.4 

• obspy 1.1.0

• pyqt 5.9.2

• scipy 1.1.0

• basemap 1.2.0

• pyproj 1.9.6 

• proj4 5.0.2

For installing the Python dependencies, please run :

conda install -c conda-forge obspy h5py basemap pyqt pip pyqtgraph

If there is any problem with the compilation of fortran source files, we recommand to install fortran using:

https://gcc.gnu.org/wiki/GFortranBinaries

## **Installation**

$ git clone  https://github.com/stephaniedurand/SeisTomoPy_V3.git

$ cd SeisTomoPy_V3

$ pip install -v -e .

This will install the package on your computer and it will create a directory SeisTomoPy_files in your home directory that should not be modified or removed for any reason, otherwise, the package won’t work.

It is possible to uninstall SeisTomoPy from anywhere on your computer with the command

$ pip uninstall SeisTomoPy