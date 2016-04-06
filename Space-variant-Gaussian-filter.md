```python
retina.Create('GaussFilter','module_ID'{'sigma','psigma','spaceVariantSigma','pspaceVariantSigma','K','pK','R0','pR0'})
```

* Parameters:
 * `psigma`: sigma value of the Gaussian filter at the center of the image
 * `pspaceVariantSigma`: (True or False) to configure a standard spatially-uniform or a space-variant Gaussian processing
 * `pK`: density constant (only for the space-variant case)
 * `pR0`: foveal radius (only for the space-variant case) 

Space-variant Gaussian filter. If the filter is configured with space-variant constants the density function used to simulate retinal cell density is as follows:

`
if(r < R0): density = 1, if(r >= R0): density = 1/(1 + K * (r-R0))
`

with `r` the radius, `R0` the foveal radius and `K` the density constant that determines the decay rate. The kernel size of the Gaussian filter is modified along the retina inversely proportional to cell density. The consequence, from the point of view of retina processing, is a higher factor of signal averaging in the retina surround (see Fig 4).

* Example:

```python
retina.Create('GaussFilter','Gauss_horizontal',{'sigma','0.3','spaceVariantSigma','True','K','0.2','R0','5.0'})
``` 
<center><img src="https://github.com/pablomc88/COREM.github.ugr/blob/master/img/Gauss.png" alt="Gaussian filtering" height="172" width="455"></center>

_Fig 4: An example of the resulting spatial profile in horizontal cells when the Gaussian filter is configured with space-variant constants. The green lines have been manually added to highlight the higher factor of signal averaging in the retina surround_