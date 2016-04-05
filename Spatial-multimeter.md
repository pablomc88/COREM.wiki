```python
retina.multimeter('spatial','title','module_ID','timeStep','ptimeStep','rowcol','prowcol','value','pvalue'},'Show','pShow') 
```

* Parameters:
 * `ptimeStep`: time to show spatial multimeter records
 * `prowcol`: select to display a row or a column in the spatial multimeter display (True or False)
 * `pvalue`: number of the row/column  
 * `pShow`: show multimeter display (True or False)

* Example:

```python
retina.multimeter('spatial','Horizontal cells','SNL_horizontal',{'timeStep','200','rowcol','True','value','12'},'Show','True')
```