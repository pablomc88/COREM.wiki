```python
retina.Input('whiteNoise'{'mean','pmean','contrast1','pcontrast1','contrast2','pcontrast2','period','pperiod','switch','pswitch','sizeX','psizeX','sizeY','psizeY'})
```

* Parameters:
 * `pmean`: mean luminance (this value is multiplied by 255)
 * `pcontrast1`: normalized contrast (between 0 and 1) for the first time interval
 * `pcontrast2`: normalized contrast (between 0 and 1) for the second time interval
 * `pperiod`: a new value is drawn from a Gaussian distribution every pperiod ms
 * `pswitch`: time to switch between the different contrasts (in ms)
 * `psizeX,psizeY`: frame size (in pixels)

Spatially-uniform white noise generator (see [Baccus2002]). It is usually used in combination with the Linear-Nonlinear (LN) multimeter (see Section \ref{sec:mult})