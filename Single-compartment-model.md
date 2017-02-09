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

where `E_L` is the leak reversal potential and `I_i(t)` represent external currents (e.g., electrode currents or linear synaptic inputs). In this case, we must define the single-compartment module with 1 or more current ports and 0 conductance ports. 

```python
retina.Create('SingleCompartment','bipolar',{'number_current_ports','1.0','number_conductance_ports','0.0','Rm','100.0','tau','10.0','E','-70.0'})
```

<center><img src="https://github.com/pablomc88/COREM.github.ugr/blob/master/img/SC_example_1.png" alt="Single-compartment" height="319" width="577"></center>

# Conductance-based neuron model

<center><img src="https://github.com/pablomc88/COREM.github.ugr/blob/master/img/SC_example_2.png" alt="Single-compartment" height="319" width="577"></center>

Generic single-compartment model of the membrane potential (updated by Euler's method):

`
C_m*dV(t)/dt = sum{I_i(t)} + sum{g_j(t) (E_j - V(t))}
`

where `C_m` is the membrane capacitance, , `g_j(t)` are conductances of ionic channels and `E_j` their reversal potentials. Ionic channels are not modeled as Hodgkin–Huxley channels since our goal is to provide models as generic as possible. These channels can be configured in COREM through combination of linear filters and static non-linearities that approximate their time- and voltage-dependent gating processes.

* Example:

```python
retina.Create('SingleCompartment','bipolar',{'number_current_ports','1.0','number_conductance_ports','1.0','Rm','1.0','tau','10.0','Cm','1200.0','E','0.0'})
```