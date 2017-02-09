# Stand-alone application

COREM has been tested:
* in Ubuntu 16.04.1, compiled with gcc 5.4
* in Ubuntu 14.04.5, compiled with gcc 4.8
* in Fedora 25, compiled with gcc 6.3

It makes use of some external and standard libraries in C++:
* CImg, an image processing toolbox (included in the software package)
* The X11 client-side library (in Ubuntu, type _sudo apt-get install libx11-dev_; in Fedora type _sudo yum groupinstall "X Software Development"_)
* PNG library (in Ubuntu, type _sudo apt-get install libpng-dev_)
* OpenMP (to speed up processing of the space-variant Gaussian filter)

The simplest startup is to compile COREM as a stand-alone application. In a terminal change the directory to the folder where COREM has been unzipped, go to `/COREM` (where makefile is located) and enter the following command:

`make`

The simulator can be executed now using an example retina script in `Retina_scripts`:

`./corem Retina_scripts/contrast.py`

# Command-line arguments

COREM is executed from command line. The argument syntax is:

`./corem [-v] [-p] <retina_script_filename>`

This command starts simulation of the specified retina model. `<retina_script_filename>` is a user text file which defines the retina model and simulation parameters. We used a .py extension for better visualization (most text editors automatically highlight python syntax) although it must be written in the COREM custom language.

`-v`: enables verbose information mainly during simulation initialization.

`-p`: shows a progress counter during simulation.

`./corem -h`: provides information about argument syntax.

# Interface module in NEST

Notes: these installation instructions are based on the tutorial "Writing an extension module" from NEST. It is necessary to download, build and install NEST 2.11 or later. Install also CMake version 2.8.12 or later. 

First we are going to define the environment variable NEST_INSTALL_DIR to contain the path to which you have installed NEST:

`export NEST_INSTALL_DIR=/Users/pablo/NEST/ins`

To build the module, change the directory to the folder where COREM has been unzipped and then go to `/COREM/NEST_Module`. Create a build directory: 

`mkdir build`

Enter this folder and start the configure process:

`cmake -Dwith-nest=${NEST_INSTALL_DIR}/bin/nest-config ..`

you can finally compile with:

`make`

`make install`

If compilation has been satisfactory we can start the module in a python script as follows:

`import nest`

`nest.Install("corem_module")`

An example python script is found in `NEST_scripts`. It can be executed from the folder `/COREM` (where makefile is located):

`python NEST_scripts/example_1.py`