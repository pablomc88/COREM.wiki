```python
retina.Create('ShortTermPlasticity','module_ID','slope','pslope','offset','poffset','exponent','pexponent','kf','pkf','kd','pkd','VInf','pVInf','tau','ptau'})
```

* Parameters:
 * `pslope`: multiplicative parameter (same as in the static non-linearity)
 * `poffset`: additive parameter (same as in the static non-linearity)
 * `pexponent`: exponential parameter (same as in the static non-linearity)
 * `pkf,pkd,ptau`: parameters of the STP (see explanation below)

In the design of this module we have assumed that the input is normalized to have zero mean (e.g., the input is the amplitude of bipolar cell's membrane potential). This module is intended to be used in the bipolar-ganglion synapse. The offset `S(t)` is continuously augmented according to the following expression:

`
S(t) = S(t) + k_{f}*(k_{s}(t)*abs(input(t)) - S(t))
`

where `k_{f}` is a parameter that specifies the fast adaptation rate and `k_{s}(t)*abs(input(t))`, with `k_{s}(t)` the slow adaptation term (explained below), limits the maximum value the offset can reach. The term `abs(input(t))` provides a rectified measure of the input synaptic activity.

Slow system transitions during prolonged periods of low and high contrast are governed then by the following equation:

`
k_{s}(t + Delta) = k_{infty}(t) + (k_{s}(t) - k_{infty}(t))*exp(-Delta/tau_{s})
`

where `tau_{s}` is the temporal constant of the slow adaptation mechanism and `k_{infty}(t)` is inversely modulated by the input activity of the cell:

`
k_{infty}(t) = k_d/(abs(input(t)))
`

`k_d` is the plasticity factor.

When adjusting these 2 parameters, `k_{f}` and `k_d`, take into account the following considerations:

* `k_{f}` must be between 0 and 1. The larger this value is, the larger the neuron response is to a high-contrast pattern.
* `k_d` must be between 0 and the maximum value of the input. We found that a value of about 10% of the maximum input works quite well in most scenarios.

The following example illustrates the typical use of this module:

```python
### Simulation parameters ###
retina.TempStep('1') # simulation step (in ms)
retina.SimTime('10000') # simulation time (in ms)
retina.NumTrials('1') # number of trials
retina.PixelsPerDegree({'1'}) # pixels per degree of visual angle
retina.DisplayDelay('0') # display delay
retina.DisplayZoom({'10.0'}) # display zoom
retina.DisplayWindows('3') # Displays per row

### Visual input ###
retina.Input('whiteNoise',{'mean','0.0004','contrast1','0.1','contrast2','0.5','period','1.0','switch','5000','sizeX','1','sizeY','1'})

### Creation of retinal modules ###
retina.Create('SingleCompartment','bipolar',{'number_current_ports','1.0','number_conductance_ports','0.0','Rm','100.0','tau','10.0','E','0.0'})
retina.Create('LinearFilter','horizontal',{'type','Gamma','tau','10.0','n','0.0'})

### Nonlinearities
retina.Create('StaticNonLinearity','SNL_horizontal',{'slope','1.0','offset','0.0','exponent','1.0'})
retina.Create('ShortTermPlasticity','SNL_ganglion',{'slope','1.0','offset','0.0','exponent','1.0','kf','0.01','kd','0.5','tau','500.0'})

### Connections ###
retina.Connect('L_cones','horizontal','Current')
retina.Connect('horizontal','SNL_horizontal','Current')
retina.Connect({'L_cones',-,'SNL_horizontal'},'bipolar','Current')
retina.Connect('bipolar','SNL_ganglion','Current')

### Displays and data analysis  ###
retina.Show('Input','False','margin','0')

### Temporal multimeters
retina.multimeter('temporal','Input','Input',{'x','0','y','0'},'Show','False')
retina.multimeter('temporal','SNL_horizontal','SNL_horizontal',{'x','0','y','0'},'Show','False')
retina.multimeter('temporal','bipolar','bipolar',{'x','0','y','0'},'Show','False')
retina.multimeter('temporal','SNL_ganglion','SNL_ganglion',{'x','0','y','0'},'Show','False')
```

Figures below show the response of `SNL_ganglion` for different values of `k_{f}` and `k_d`:

<center><img src="https://github.com/pablomc88/COREM.github.ugr/blob/master/img/STP_1.png" alt="Short term synaptic plasticity" height="306" width="406"></center>

<center><img src="https://github.com/pablomc88/COREM.github.ugr/blob/master/img/STP_2.png" alt="Short term synaptic plasticity" height="306" width="406"></center>