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

<center><img src="https://github.com/pablomc88/COREM.github.ugr/blob/master/img/STP_1.png" alt="Single-compartment" height="306" width="406"></center>

<center><img src="https://github.com/pablomc88/COREM.github.ugr/blob/master/img/STP_2.png" alt="Single-compartment" height="306" width="406"></center>