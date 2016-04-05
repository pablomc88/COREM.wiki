```python
retina.Create('ShortTermPlasticity','module_ID','slope','pslope','offset','poffset','exponent','pexponent','kf','pkf','kd','pkd','VInf','pVInf','tau','ptau'})
```

* Parameters:
 * `pslope`: multiplicative parameter (same as in the static non-linearity)
 * `poffset`: additive parameter (same as in the static non-linearity)
 * `pexponent`: exponential parameter (same as in the static non-linearity)
 * `pkf,pkd,ptau`: parameters of the STP (see explanation below)

Short-term plasticity synapse. Assuming the input function is normalized to have zero mean, the offset `S(t)` is continuously augmented an amount proportional to the variance of the input:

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

* Example:

```python
retina.Create('ShortTermPlasticity','SNL_ganglion',{'slope','1.0','offset','-87.0','exponent','1.0','kf','0.1','kd','2.14','VInf','9.0','tau','12000'})
```