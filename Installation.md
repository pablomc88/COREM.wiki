# Stand-alone application
COREM compiles under Linux with gcc (last tested version: 4.6.3). It makes use of some external and standard libraries in C++:
* CImg, an image processing toolbox (included in the software package)
* The X11 client-side library (used by CImg)
* OpenMP (to speed up processing of the space-variant Gaussian filter)

The simplest startup is to compile COREM as a stand-alone application. In a terminal change the directory to the folder where COREM has been unzipped and enter the following commands:

`make`

`make install`

Notes: `make install` could require `sudo` if the folder where the executable is copied (`/usr/local/bin/`) has administrator privileges. 

The simulator can be executed now using the example retina script in `Retina_scripts`:

`corem Retina_scripts/example_1.py`

(popup windows `Horizontal cells` and `Ganglion cells` must be closed manually to continue simulation, as explained in [First steps:overview of the retina script](https://github.com/pablomc88/COREM/wiki/First-steps:-overview-of-the-retina-script))

# Extension module of NEST

## Prerequisites

Loading an extension module fails when NEST 2.8.0 is built with gcc 4.7.2 under Linux (later NEST releases have not been tested yet). Defining a linkage for time constants in c file fixes the problem. In `nestkernel/nest_time.cpp`, add the following lines (marked by +):

```C++
nest::double_t Time::Range::MS_PER_STEP = TICS_PER_STEP / TICS_PER_MS;
nest::double_t Time::Range::STEPS_PER_MS = 1 / Time::Range::MS_PER_STEP;

// define for unit -- const'ness is in the header
// should only be necessary when not folded away
// by the compiler as compile time consts
(+)const tic_t Time::LimitPosInf::tics;
(+)const delay Time::LimitPosInf::steps;
(+)const tic_t Time::LimitNegInf::tics;
(+)const delay Time::LimitNegInf::steps;

tic_t
Time::compute_max()
```

We also need to define the environment variable `NEST_INSTALL_DIR` with the path where you have installed NEST, e.g. using bash:

`export NEST_INSTALL_DIR=/home/pablo/nest/`

## Build an install the module

To build COREM as an extension module of NEST, first change to `NEST_Module/COREM_Module` and prepare by typing:

`./bootstrap.sh`

Leave `COREM_Module` and go to `build` directory:

`cd ../build/`

Execute the 3 commands:

`../COREM_Module/configure --with-nest=$NEST_INSTALL_DIR/bin/nest-config`

`make`

`make install`

The module will then be installed to `$NEST_INSTALL_DIR`. Set your `LD_LIBRARY_PATH`  to include `$NEST_INSTALL_DIR/lib/nest`. Start NEST in Python and load the module by typing:

`nest.Install("COREM")`