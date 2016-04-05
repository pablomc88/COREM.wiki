```python
retina.Create('LinearFilter','module_ID',{'type','ptype','tau','ptau','n','pn'})
```

* Parameters:
 * `ptype`: exponential ('Exp') or Gamma ('Gamma')
 * `ptau`: temporal constant (in ms)
 * `pn`: filtering stages in cascade (only for Gamma)

Temporal recursive linear filtering whose kernel can be either exponential or gamma.

* Example:

```python
retina.Create('LinearFilter','tmp_horizontal',{'type','Gamma','tau','20.0','n','1.0'})
```