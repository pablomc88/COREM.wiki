```python
retina.multimeter('temporal','title','module_ID',{'x','px','y','py'},'Show','pShow','startTime','pstartTime')
```

* Parameters:
 * `px,py`: pixel coordinates to show records 
 * `pShow`: show multimeter display (True or False)
 * `pstartTime`: start time to plot

* Example:

```python
retina.multimeter('temporal','Ganglion cell','SNL_ganglion',{'x','5','y','5'},'Show','True','startTime','100')
```

It is also possible to save temporal records of all cells to file by using a 'temporal_all' multimeter, e.g.:

```python
retina.multimeter('temporal_all','Ganglion cell','SNL_ganglion',{'x','5','y','5'},'Show','True','startTime','100')
```