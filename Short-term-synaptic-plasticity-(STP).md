```python
retina.Create('ShortTermPlasticity','module_ID','slope','pslope','offset','poffset','exponent','pexponent','kf','pkf','kd','pkd','VInf','pVInf','tau','ptau'})
```

* Parameters:
 * `pslope`: multiplicative parameter (same as in the static non-linearity)
 * `poffset`: additive parameter (same as in the static non-linearity)
 * `pexponent`: exponential parameter (same as in the static non-linearity)
 * `pkf,pkd,pVInf,ptau`: parameters of the STP

Short-term plasticity synapse (description of the implemented equations can be found in the associated publication of this software).

* Example:

```python
retina.Create('ShortTermPlasticity','SNL_ganglion',{'slope','1.0','offset','-87.0','exponent','1.0','kf','0.1','kd','2.14','VInf','9.0','tau','12000'})
```