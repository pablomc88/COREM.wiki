# Installation

COREM compiles under Linux with gcc (last tested version: 4.6.3). It makes use of some external and standard libraries in C++:
* CImg, an image processing toolbox (included in the software package)
* The X11 client-side library (used by CImg)
* OpenMP (to speed up processing of the space-variant Gaussian filter)

The simplest startup is to compile COREM as a stand-alone application. in a terminal change the directory to the folder where COREM has been unzipped and enter the following command:

`make`

The simulator can be executed now using the default retina script:

`./COREM`

or a different retina script located in directory Retina_scripts:

`./COREM example_1.py`

## Extension module in NEST

