# Introduction

The objectives of this tutorial are to get familiar with the different simulation tools that can be configured in COREM. In this tutorial we will see:

* how to compile COREM and its interface module in NEST
* a first example retina script that describes a whole retina model
* the different types of visual stimuli that can feed a retina model
* how to create and connect the different computational retina microcircuits
* the use of multimeters to analyze simulation results
* a set of retina models fitted to electrophysiological data 

## Directory structure of COREM

We chose a simple Makefile project for code compilation. Object files and the executable are created in predefined folders. These folders and others files included in the directory structure of COREM are listed below.

* **Makefile**: defines the directives for code compilation and creating the executable
* **src**: source code of COREM
* **Build**: compiled objects files are saved to this folder
* **CImg-1.6.0_rolling141127**: the CImg Library package (doesn't need to be compiled)
* **input_sequences**: some example image sequences to be loaded by the retina script
* **NEST_Module**: source code and (proposed) build folder of the interface module in NEST
* **NEST_scripts**: a set of python scripts to test this module  
* **Retina_scripts**: scripts that define the retina models
* **results**: files with simulation results
 