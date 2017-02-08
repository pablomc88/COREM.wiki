# Creating our first retina model

This section presents a general example of the retina script. The aim is to show the main features of the syntax used to configure the retina script. The retina model implemented in this script processes an input sequence of images based on a general retina architecture that includes all neuron types. Temporal evolution and spatial arrangement of some neurons' membrane potentials are recorded by multimeters and displayed during and after simulation. 

We will use the retina script `example_1.py` in `Retina_scripts`. Note that the retina scripts are not python code, they can take any filename extension. We chose a python extension for improving their visualization in a syntax highlighted code editor. 

The first lines are mandatory in every retina script and allow configuration of the simulation, like the simulation step, simulation time and number of repetitions of the experiment (number of trials). For random input stimuli (white noise or jittering gratings) the number of trials determines the number of samples used to average results. With image sequences this parameter is set to 1.

```python
### Simulation parameters ###

retina.TempStep('1') # simulation step (in ms)
retina.SimTime('1200') # simulation time (in ms)
retina.NumTrials('1') # number of trials
retina.PixelsPerDegree({'5'}) # pixels per degree of visual angle
retina.DisplayDelay('0') # display delay
retina.DisplayZoom({'10.0'}) # display zoom
retina.DisplayWindows('3') # Display windows per row 
```

The parameter `PixelsPerDegree` sets the distance between the visual input stimulus and the simulated retina. It affects spatial signal integration. The last three parameters control display settings: visualization delay, display zoom and spatial arrangement of windows.

The next line of code defines the type of visual input. We use a sequence of 12 images that represents the onset (at 100 ms) and offset (at 1100 ms) of a white square over a black background. When an input sequence of images is used, `InputFramePeriod` is the number of times (in simulation steps) that every image in the sequence is projected to the retina. In our example, the sequence contains 12 images (see below) so that every image is shown for 100 ms. Don't forget to change the sequence path to the path in your system!

```python
### Visual input ###

# Folder that contains the input sequence
retina.Input('sequence','input_sequences/Weberlaw/0_255/',{'InputFramePeriod','100'})
```

We then create the set of computational retinal microcircuits used by our retina model. The syntax used is: 

```python
retina.Create('type','ID',{'list of parameters'})
```

In COREM, a retinal cell is usually formed by three processing stages: spatial filtering, temporal integration and nonlinearity. However, these processing stages of a cell are not a fixed structure since they can represent different biological mechanisms. For instance, the Gaussian filter may represent either pre-synaptic signal integration or gap-junctions among different cells of the same type. The main goal of COREM is to be sufficiently configurable to give the possibility of modelling a cell in multiple ways.

```python
### Creation of computational retinal microcircuits ###

# Temporal modules
retina.Create('LinearFilter','tmp_photoreceptors',{'type','Gamma','tau','30.0','n','10.0'})
retina.Create('LinearFilter','tmp_horizontal',{'type','Gamma','tau','20.0','n','1.0'})
retina.Create('SingleCompartment','tmp_bipolar',{'number_current_ports','1.0','number_conductance_ports','1.0','Rm','1.0','tau','10.0','Cm','100.0','E','0.0'})
retina.Create('LinearFilter','tmp_amacrine',{'type','Gamma','tau','10.0','n','1.0'})

# Spatial filters
retina.Create('GaussFilter','Gauss_horizontal',{'sigma','0.3','spaceVariantSigma','False'})
retina.Create('GaussFilter','Gauss_bipolar',{'sigma','0.1','spaceVariantSigma','False'})
retina.Create('GaussFilter','Gauss_amacrine',{'sigma','0.3','spaceVariantSigma','False'})
retina.Create('GaussFilter','Gauss_ganglion',{'sigma','0.2','spaceVariantSigma','False'})

# Nonlinearities
retina.Create('StaticNonLinearity','SNL_photoreceptors',{'slope','-0.1','offset','0.0','exponent','1.0'})
retina.Create('StaticNonLinearity','SNL_horizontal',{'slope','1.0','offset','0.0','exponent','1.0'})
retina.Create('StaticNonLinearity','SNL_amacrine',{'slope','0.2','offset','1.0','exponent','2.0'})
retina.Create('StaticNonLinearity','SNL_bipolar',{'slope','10.0','offset','0.0','exponent','1.0','threshold','0.0'})
retina.Create('StaticNonLinearity','SNL_ganglion',{'slope','5.0','offset','0.0','exponent','1.0'})
```

Computational microcircuits are connected according to the next scheme:

```python
retina.Connect('from_ID','to_ID','Current/Conductance')
```

Every new connection is added to either the list of current input ports or the list of conductance input ports (only for the module `SingleCompartment`). Operators **+** and **-** can be used to describe linear synaptic interactions of modules (e.g., see the Outer Plexiform Layer).

```python
### Connections ###

# Phototransduction
retina.Connect('L_cones','tmp_photoreceptors','Current')
retina.Connect('tmp_photoreceptors','SNL_photoreceptors','Current')

# Horizontal cells
retina.Connect('SNL_photoreceptors','Gauss_horizontal','Current')
retina.Connect('Gauss_horizontal','tmp_horizontal','Current')
retina.Connect('tmp_horizontal','SNL_horizontal','Current')

# Subtraction at Outer Plexiform Layer
retina.Connect({'SNL_horizontal',-,'SNL_photoreceptors'},'Gauss_bipolar','Current')
retina.Connect('Gauss_bipolar','tmp_bipolar','Current')
retina.Connect('tmp_bipolar','SNL_bipolar','Current')

# Gain control at Inner Plexiform Layer
retina.Connect('SNL_bipolar','Gauss_amacrine','Current')
retina.Connect('Gauss_amacrine','tmp_amacrine','Current')
retina.Connect('tmp_amacrine','SNL_amacrine','Current')
retina.Connect('SNL_amacrine','tmp_bipolar','Conductance')

# Bipolar-ganglion synapse
retina.Connect('SNL_bipolar','Gauss_ganglion','Current')
retina.Connect('Gauss_ganglion','SNL_ganglion','Current')

# Connection with NEST
retina.Connect('SNL_ganglion','Output','Current')
```

To display the output of a module during simulation, we make use of the command `retina.Show()`. With `margin` we set a framework of visualization. In the case we are not interested in showing outer edges (because of distortions produced by the spatial filtering, for example) this parameter can be configured with values greater than 0.

Two spatial multimeters and one temporal multimeter have been added to our example script. While records of spatial multimeters are shown in the time specified by `timeStep`, temporal records are displayed when simulation stops. An example of the type of displays generated by the simulator is shown in Fig. 1. Simulation is paused every time a display pops up. They must be manually closed to continue simulation.

```python
### Displays and data analysis  ###

retina.Show('Input','True','margin','0')
retina.Show('SNL_photoreceptors','True','margin','0')
retina.Show('SNL_horizontal','True','margin','0')
retina.Show('SNL_bipolar','True','margin','0')
retina.Show('SNL_amacrine','True','margin','0')
retina.Show('SNL_ganglion','True','margin','0')

# Spatial multimeters of row/col 12th at 200 ms
# row selection
retina.multimeter('spatial','Horizontal cells','SNL_horizontal',{'timeStep','200','rowcol','True','value','12'},'Show','True')
# col selection
retina.multimeter('spatial','Horizontal cells','SNL_horizontal',{'timeStep','200','rowcol','False','value','12'},'Show','True')

# Temporal multimeter of ganglion cell at (5,5)
retina.multimeter('temporal','Ganglion cell','SNL_ganglion',{'x','5','y','5'},'Show','True')
```
<center><img src="https://github.com/pablomc88/COREM.github.ugr/blob/master/img/COREM_1.png" alt="simulation displays" height="303" width="667"></center>

_Fig 1: Displays showing the input stimulus and outputs of modules in `example_1.py` at time step 200 ms. The spatial multimeter (bottom right corner) plots output values of horizontal cells for row number 12. Note that values represented in these displays do not necessarily correspond with membrane potentials. Their meaning depends on the interpretation that the user wants to give to them. In this example, the photoreceptor display represents membrane potential of cones but the ganglion display refers to pre-synaptic input current of ganglion cells. Note as well that values of membrane potentials and synaptic currents may not be scaled to real values, this is just an example._

If COREM has been compiled as an extension module of NEST, it is also possible to simulate the spike output of ganglion cells in the NEST environment. When connecting COREM with NEST, simulation is driven by the latter one, which periodically sends update requests and receives data of the analog presynaptic current of ganglion cells. To illustrate this, a piece of code in NEST is shown below (`NEST_scripts/example_1.py`). It simply connects the retina interface of COREM with iaf_psc_alpha neurons and show a raster plot of spikes generated by ganglion cells (see Fig. 2).

```python
#!/usr/bin/python
# coding: utf-8

import nest
import nest.raster_plot
import numpy as np
import matplotlib.pyplot as plt

# simulation parameters
ganglionCells = 25*25
simTime = 1200.0

# Reset kernel and network
nest.ResetKernel()
nest.ResetNetwork()

# Number of threads (must be 1) and resolution (the same of the retina script)
nest.SetKernelStatus({"local_num_threads": 1,'resolution': 1.0})

# Install module just once
model = nest.Models(mtype='nodes',sel='corem')
if not model:
    nest.Install("corem_module")

# Create spike detector and spiking nodes
mult = nest.Create('spike_detector',1)
spikingGanglion=nest.Create('iaf_psc_alpha',ganglionCells,{'E_L':-56.0})
nest.Connect(spikingGanglion,mult)

# COREM nodes
for i in range(0,ganglionCells):
        g=nest.Create('corem',1,{'port':float(i),'file':"Retina_scripts/example_1.py"})
	nest.Connect(g,[spikingGanglion[i]])

# Simulation
nest.Simulate(simTime)

# Raster plot
nest.raster_plot.from_device(mult,hist=False)
plt.show()
```

<center><img src="https://github.com/pablomc88/COREM.github.ugr/blob/master/img/COREM_2.png" alt="spiking raster plot" height="319" width="577"></center>

_Fig 2: Raster plot of spikes generated by ganglion cells. The different firing patterns across cells represent three distinct regions of the image: enhanced edges of the square, attenuated center of the square and inhibited background._