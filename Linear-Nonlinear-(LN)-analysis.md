```python
retina.multimeter('Linear-Nonlinear','title','module_ID',{'x','px','y','py','segment','psegment','interval','pinterval','start','pstart','stop','pstop','Show','pShow'}
```

* Parameters:
 * `ptimeStep`: time to show spatial multimeter records
 * `prowcol`: select to display a row or a column in the spatial multimeter display (True or False)
 * `pvalue`: number of the row/column
 * `px,py`: pixel coordinates to show records (temporal and LN analysis)
 * `psegment`: segment length to average values of the input sequence (LN analysis)
 * `pinterval`: averaging period (LN analysis)
 * `pstart,pstop`: delimit the time interval to calculate the LN analysis  
 * `pShow`: show multimeter display (True or False)

* Example:

```python
retina.Create('ShortTermPlasticity','SNL_ganglion','slope','1.0','offset','-87.0','exponent','1.0','kf','0.1','kd','2.14','VInf','9.0','tau','12000'})
```

<center><img src="https://github.com/pablomc88/COREM.github.ugr/blob/master/img/LN_example.png" alt="Gaussian filtering" height="200" width="500"></center>

_Fig 5: LN analysis (Linear Filter and Static Nonlinearity) of the retina model `contrast.py`_