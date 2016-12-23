```python
retina.Create('SingleCompartment','module_ID','number_current_ports','pnumber_current_ports','number_conductance_ports','pnumber_conductance_ports','Rm','pRm','tau','ptau','Cm','pCm','E','pE'})
```

* Parameters:
 * `pnumber_current_ports`: number of current input ports
 * `pnumber_conductance_ports`: number of conductance input ports
 * `pRm`: Membrane resistance
 * `ptau`: Membrane temporal constant
 * `pCm`: membrane capacitance
 * `pE`: reversal potential for all channels

Generic single-compartment model of the membrane potential (updated by Euler's method):

`
C_m*dV(t)/dt = sum{I_i(t)} + sum{g_j(t) (E_j - V(t))}
`

where `C_m` is the membrane capacitance, `I_i(t)` represent external currents (e.g., electrode currents or linear synaptic inputs), `g_j(t)` are conductances of ionic channels and `E_j` their reversal potentials. Ionic channels are not modeled as Hodgkin–Huxley channels since our goal is to provide models as generic as possible. These channels can be configured in COREM through combination of linear filters and static non-linearities that approximate their time- and voltage-dependent gating processes.

* Example:

```python
retina.Create('SingleCompartment','bipolar',{'number_current_ports','1.0','number_conductance_ports','1.0','Rm','1.0','tau','10.0','Cm','1200.0','E','0.0'})
```