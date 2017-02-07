# Introduction

The objective of this tutorial is to get familiar with the different simulation tools that can be configured in COREM. In this tutorial we will see:

* how to compile COREM and its interface module in NEST
* a first example retina script that describes a whole retina model
* the different types of visual stimuli that can feed a retina model
* how to create and connect the different computational retina microcircuits
* the use of multimeters to analyze simulation results
* a set of retina models implemented in COREM 

## Directory structure of COREM

We chose a simple Makefile project for code compilation. Object files are created in predefined folders. These folders and others files included in the directory structure of COREM are listed below.

* **Makefile**: defines the directives for code compilation and creating the executable
* **src**: source code of COREM
* **Build**: compiled objects files are saved to this folder
* **CImg-1.6.0_rolling141127**: the CImg Library package (doesn't need to be compiled)
* **input_sequences**: some example image sequences to be loaded by the retina script
* **NEST_Module**: source code of the interface module implemented in NEST
* **NEST_scripts**: python scripts to test the interface module 
* **Retina_scripts**: scripts that define the retina models
 