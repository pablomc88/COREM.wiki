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