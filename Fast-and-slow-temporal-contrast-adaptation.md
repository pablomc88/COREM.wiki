Adaptation to the variance of light intensities is known as temporal contrast adaptation. After a change in contrast, retinal cells express at least two adaptive mechanisms: a fast change in the response occurs within the first tens of milliseconds and a slow component over some tens of seconds following the contrast switch. When the stimulus environment changes from a low to high variance, temporal filtering quickly accelerates, sensitivity decreases, and the average response increases. For a high contrast pattern maintained over time, a slow decay in the average response is produced that opposes the fast change in the cell’s baseline. Upon a decrease in contrast, all these changes reverse direction. The
time constants for slow adaptation are asymmetric, with the baseline decaying faster in high contrast than it rises in low contrast.

Our goal was to accurately predict intracellular recordings of ganglion cell’s membrane potential [1] by capturing all adaptive features of temporal filtering and the static nonlinearity in the LN analysis. Gain control in the subthreshold response of ganglion cells originates from gain control of its excitatory bipolar cell inputs. We implemented an intrinsic mechanism for gain control at the level of bipolar cells, which can account for most of the fast-onset contrast adaptation,46,47 and another mechanism of STP at the bipolar-to-ganglion synapse. The retina script is `contrast.py`.

**[1] Ozuysal, Y., & Baccus, S. A. (2012). Linking the computational structure of variance adaptation to biophysical mechanisms. Neuron, 73(5), 1002-1015.**

```python
### Simulation parameters ###

retina.TempStep('5') # simulation step (in ms)
retina.SimTime('40000') # simulation time (in ms)
retina.NumTrials('30') # number of trials
retina.PixelsPerDegree({'1'}) # pixels per degree of visual angle
retina.NRepetitions('1') # number of simulation steps every image in the input sequence is repeated
retina.DisplayDelay('0') # display delay
retina.DisplayZoom({'10.0'}) # display zoom
retina.DisplayWindows('3') # Displays per row

### Visual input ###

retina.Input('whiteNoise',{'mean','0.5','contrast1','0.5','contrast2','0.1','period','1.0','switch','20000','sizeX','1','sizeY','1'})

### Creation of computational retinal microcircuits ###

# Temporal modules
retina.Create('LinearFilter','photoreceptors',{'type','Gamma','tau','75.68','n','9.74'})
retina.Create('LinearFilter','horizontal',{'type','Gamma','tau','45.49','n','6.37'})
retina.Create('SingleCompartment','bipolar',{'number_current_ports','1.0','number_conductance_ports','1.0','Rm','1.0','tau','10.0','Cm','1200.0','E','0.0'})
retina.Create('LinearFilter','conductance',{'type','Gamma','tau','31.0','n','5.0'})

# Nonlinearities
retina.Create('StaticNonLinearity','SNL_photoreceptors',{'slope','-1.0','offset','0.0','exponent','1.0'})
retina.Create('StaticNonLinearity','SNL_horizontal',{'slope','1.007','offset','0.825','exponent','1.0'})
retina.Create('StaticNonLinearity','SNL_conductance',{'slope','70.77','offset','6.64','exponent','2.0'})
retina.Create('StaticNonLinearity','SNL_bipolar',{'slope','66.8','offset','4.21','exponent','1.0'})
retina.Create('ShortTermPlasticity','SNL_ganglion',{'slope','0.52','offset','-95.0','exponent','1.0','kf','0.5','kd','6.0','tau','12000.0'})
retina.Create('StaticNonLinearity','SNL_ganglion_static',{'slope','1.0','offset','-3.0','exponent','1.0','threshold','-81.0'})

### Connections ###

retina.Connect('L_cones','photoreceptors','Current')
retina.Connect('photoreceptors','SNL_photoreceptors','Current')
retina.Connect('SNL_photoreceptors','horizontal','Current')
retina.Connect('horizontal','SNL_horizontal','Current')
retina.Connect({'SNL_photoreceptors',-,'SNL_horizontal'},'bipolar','Current')

retina.Connect('bipolar','SNL_conductance','Current')
retina.Connect('SNL_conductance','conductance','Current')
retina.Connect('conductance','bipolar','Conductance')

retina.Connect('bipolar','SNL_bipolar','Current')
retina.Connect('SNL_bipolar','SNL_ganglion','Current')
retina.Connect('SNL_ganglion','SNL_ganglion_static','Current')

### Displays and data analysis  ###
retina.Show('Input','False','margin','0')

# LN multimeter
retina.multimeter('Linear-Nonlinear','Ganglion cell','SNL_ganglion_static',{'x','0','y','0','segment','1000.0','interval','10.0','start','21000','stop','30000.0','Show','True'}

```