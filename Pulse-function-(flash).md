```python
retina.Input('impulse'{'start','pstart','stop','pstop','amplitude','pamplitude','offset','poffset','sizeX','psizeX','sizeY','pSizeY'})
```

* Parameters:
 * `pstart`: onset of the impulse (in ms)
 * `pstop`: offset of the impulse (in ms)
 * `amplitude`: amplitude of the impulse (unitless) 
 * `poffset`: mean luminance (unitless)
 * `psizeX,psizeY`: frame size (in pixels)

Spatially-uniform flash starting at `pstart`, with duration `pstop - pstart`.

* Example:

```python
retina.Input('impulse','start','100.0','stop','300.0','amplitude','255.0','offset','0.0','sizeX','200','sizeY','200'})
```