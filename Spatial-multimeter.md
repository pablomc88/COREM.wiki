```python
retina.multimeter('spatial','title','module_ID','timeStep','ptimeStep','rowcol','prowcol','value','pvalue'},'Show','pShow') 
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