```python
retina.Input('grating',{'type','ptype','step','pstep','length1','plength1','length2','plength2','length3','plength3','sizeX','psizeX','sizeY','psizeY','freq','pfreq','period','pperiod','Lum','pLum','Contr','pContr','phi_s','pphi_s','phi_t','pphi_t','orientation','porientation','red_weight','pred_weight','green_weight','pgreen_weight','blue_weight','pblue_weight','red_phase','pred_phase','green_phase','pgreen_phase','blue_phase','pblue_phase'})
```

* Parameters:
 * `ptype`: type of grating (drifting = 0, static and oscillating = 1, static and reversing = 2)
 * `pstep`: time step of one frame (in seconds)
 * `plength1`: length of time before grating apparition (in seconds)
 * `plength2`: length of first grating apparition (in seconds)
 * `plength3`: length of reversed grating apparition (in case of type=2, in seconds)
 * `psizeX,psizeY`: frame size (in pixels)
 * `pfreq`: temporal frequency (in Hertz)
 * `pperiod`: spatial period (in pixels)
 * `pLum`: mean luminance (unitless)
 * `pContr`: normalized contrast (between 0 and 1)
 * `pphi_s`: spatial phase of central pixel at time zero (in multiples of pi)
 * `pphi_t`: temporal phase of signal at time zero (in multiples of pi)
 * `porientation`: orientation of the grating (in rad)
 * `pred_weight,pgreen_weight,pblue_weight`: weight of each color channel
 * `pred_phase,pgreen_phase,pblue_phase`: initial phase for each color channel

Create a sinusoidal grating (the typical type is drifting grating, `ptype=0`). Gratings of different temporal and spatial frequency can be configured (`pfreq,pperiod`), as well as luminance or cone-isolating gratings (`pred_weight,pgreen_weight,pblue_weight`).

* Example:
```python
retina.Input('grating',{'type','0','step','0.001','length1','0.0','length2','4.0','length3','0.0','sizeX','200','sizeY','200','freq','2.5','period','40.0','Lum','100.0','Contr','0.5','phi_s','0.0','phi_t','0.0','orientation','0.0','red_weight','1.0','green_weight','1.0','blue_weight','1.0','red_phase','0.0','green_phase','0.0','blue_phase','0.0'})
```