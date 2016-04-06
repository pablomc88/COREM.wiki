```python
retina.Input('fixationalMovGrating'{'sizeX','psizeX','sizeY','psizeY','circle_radius','pcircle_radius','jitter_period','pjitter_period','spatial_period','pspatial_period','step_size','pstep_size','Lum','pLum','Contr','pContr','orientation','porientation','red_weight','pred_weight','green_weight','pgreen_weight','blue_weight','pblue_weight','type1','ptype1','type2','ptype2','switch','pswitch'})
```

* Parameters:
 * `psizeX,psizeY`: frame size (in pixels)
 * `pcircle_radius`: radius of the center circular grating (in pixels)
 * `pjitter_period`: temporal period of the jitter (in ms)
 * `pspatial_period`: spatial period (in pixels)
 * `pstep_size`: step size of the jitter (in pixels)
 * `pLum`: mean luminance (unitless)
 * `pContr`: normalized contrast (between 0 and 1)
 * `porientation`: orientation of the grating (in rad)
 * `pred_weight,pgreen_weight,pblue_weight`: weight of each color channel
 * `ptype1`: relative jittering between the center and the surround during the first interval (global motion = 1, differential motion = 0)
 * `ptype2`: relative jittering between the center and the surround during the second interval (global motion = 1, differential motion = 0)
 * `pswitch`: time to switch between the different types of jittering (in ms)

Create a jittering grating to reproduce retinal adaptation to object motion as described in [olveczky2003segregation, olveczky2007retinal].

* Example:

```python
retina.Input('fixationalMovGrating',{'sizeX','200','sizeY','200','circle_radius','40','jitter_period','15.0','spatial_period','40','step_size','5.0','Lum','100.0','Contr','0.5','orientation','0.0','red_weight','1.0','green_weight','1.0','blue_weight','1.0','type1','0','type2','1','switch','500'})
```

<center><img src="https://github.com/pablomc88/COREM.github.ugr/blob/master/img/gratings.png" alt="Jittering grating" height="319" width="577"></center>

Fig 3: _Parameters `ptype1` and `ptype2` define the relative jittering between the center and the surround (global motion = 1, differential motion = 0)_