```python
retina.Create('SingleCompartment','module_ID','number_current_ports','pnumber_current_ports','number_conductance_ports','pnumber_conductance_ports','Rm','pRm','tau','ptau','Cm','pCm','E',{'pE1','pE2'}})
```

* Parameters:
 * `pnumber_current_ports`: number of current input ports
 * `pnumber_conductance_ports`: number of conductance input ports
 * `pRm`: Membrane resistance (leak resistance)
 * `ptau`: Membrane temporal constant
 * `pCm`: membrane capacitance
 * `pE1`,`pE2`,...: reversal potentials of channels

There are two possible configuration of the single-compartment model: as a passive membrane potential or as a conductance-based neuron model.

# Passive membrane potential

In this configuration, membrane dynamics are updated according to a passive neuron in which the membrane conductance is modeled as a single passive leakage term:

`
tau_m dV_m(t)/dt = E_L - V_m(t) + R_m sum{I_i(t)}
`

where `E_L` is the leak reversal potential and `I_i(t)` represent external currents (e.g., electrode currents or linear synaptic inputs). In this case, we must define the single-compartment module with 1 or more current ports and 0 conductance ports. In the following example, we have created a single-compartment module that takes typical values, R_m = 100 M Ohm, tau_m = 10 ms and E_L = -70 mV, and that receives a 200-ms current pulse of amplitude 0.1 pA.

```python
### Simulation parameters ###
retina.TempStep('1') # simulation step (in ms)
retina.SimTime('1000') # simulation time (in ms)
retina.NumTrials('1') # number of trials
retina.PixelsPerDegree({'1'}) # pixels per degree of visual angle
retina.DisplayDelay('0') # display delay
retina.DisplayZoom({'10.0'}) # display zoom
retina.DisplayWindows('3') # Displays per row

### Visual input ###
retina.Input('impulse',{'start','300.0','stop','500.0','amplitude','0.1','offset','0.0','sizeX','1','sizeY','1'})

### Creation of the single-compartment model ###
retina.Create('SingleCompartment','bipolar',{'number_current_ports','1.0','number_conductance_ports','0.0','Rm','100.0','tau','10.0','E','-70.0'})

### Connections ###
retina.Connect('L_cones','bipolar','Current')

### Displays and data analysis  ###
retina.Show('Input','False','margin','0')

# Temporal multimeters
retina.multimeter('temporal','bipolar','bipolar',{'x','0','y','0'},'Show','False')
```

<center><img src="https://github.com/pablomc88/COREM.github.ugr/blob/master/img/SC_example_1.png" alt="Single-compartment" height="306" width="406"></center>

# Conductance-based neuron model

<center><img src="https://github.com/pablomc88/COREM.github.ugr/blob/master/img/SC_example_2.png" alt="Single-compartment" height="306" width="406"></center>

Generic single-compartment model of the membrane potential (updated by Euler's method):

`
C_m*dV(t)/dt = sum{I_i(t)} + sum{g_j(t) (E_j - V(t))}
`

where `C_m` is the membrane capacitance, , `g_j(t)` are conductances of ionic channels and `E_j` their reversal potentials. Ionic channels are not modeled as Hodgkin–Huxley channels since our goal is to provide models as generic as possible. These channels can be configured in COREM through combination of linear filters and static non-linearities that approximate their time- and voltage-dependent gating processes.

* Example:

```python
retina.Create('SingleCompartment','bipolar',{'number_current_ports','1.0','number_conductance_ports','1.0','Rm','1.0','tau','10.0','Cm','1200.0','E','0.0'})
```