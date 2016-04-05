```python
retina.Create('StaticNonLinearity','module_ID','slope','pslope','offset','poffset','exponent','pexponent','threshold','pthreshold'})
```

```python
retina.Create('SigmoidNonLinearity','module_ID',{'slope','pslope','offset','poffset','max','pmax'})
```

```python
retina.Create('SymmetricSigmoidNonLinearity','module_ID',{'slope','pslope','offset','poffset','max','pmax'})
```

```python 
retina.Create('CustomNonLinearity','module_ID','start','pstart_1','end','pend_1','slope','pslope_1','offset','poffset_1','exponent','pexponent_1',...,'start','pstart_n','end','pend_n','slope','pslope_n','offset','poffset_n','exponent','pexponent_n'})
```

* Parameters:
 * `pslope`: multiplicative parameter
 * `poffset`: additive parameter
 * `pexponent`: exponential parameter
 * `pthreshold`: threshold of the function
 * `pmax`: maximum achievable by sigmoid function 
 * `pstart,pstop`: interval delimiters in the piecewise function

These four functions form a set of commonly used static nonlinearities. The standard nonlinearity is: 

`
y_{x>threshold}(x) = slope*x^(exponent) + offset
`

A sigmoid function is defined by:

`
y(x) = max/(1 + exp(-slope*x + offset))
`

and the symmetric sigmoid function:

`
y(x) = sign(x)*max/(1 + exp(-slope*abs(x) + offset))
`

The `CustomNonLinearity` implements a piecewise function in which terms `start` and `stop` delimit its intervals.

* Example:

```python
retina.Create('StaticNonLinearity','SNL_horizontal',{'slope','1.0','offset','0.0','exponent','1.0'})
```