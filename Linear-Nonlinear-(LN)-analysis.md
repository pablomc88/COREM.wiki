```python
retina.multimeter('Linear-Nonlinear','title','module_ID',{'x','px','y','py','segment','psegment','interval','pinterval','start','pstart','stop','pstop','rangePlot','prangePlot','Show','pShow'}
```

* Parameters:
 * `px,py`: pixel coordinates to show records
 * `psegment`: segment length to average values of the input sequence
 * `pinterval`: averaging period
 * `pstart,pstop`: delimit the time interval to calculate the LN analysis  
 * `pShow`: show multimeter display (True or False)
 * `prangePlot`: Time range to plot the F filter

* Example:

```python
retina.multimeter('Linear-Nonlinear','Ganglion cell','SNL_ganglion_static',{'x','0','y','0','segment','1000.0','interval','10.0','start','21000','stop','30000.0','rangePlot','330','Show','True'}
```

<center><img src="https://github.com/pablomc88/COREM.github.ugr/blob/master/img/LN_example.png" alt="Gaussian filtering" height="200" width="500"></center>

_Fig 5: LN analysis (Linear Filter and Static Nonlinearity) of the retina model `contrast.py`_