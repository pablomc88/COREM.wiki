```python
retina.Input('sequence','path_to_seq',{'InputFramePeriod','IFP','SkipNInitFrames','SIF','RepeatLastFrame','RLF'})
```

* Parameters: 
 * `path_to_seq`: directory that contains the image sequence or a single video file (.inr file format).
 * `IFP`: time in ms every image is shown. It sets the frame rate of the video sequence. For example, a frame rate of 10 frames/s is indicated by IFP = 100
 * `SIF`: Number of frames discarded from the beginning.
 * `RLF`: If this parameter is different from 0, the last frame of the series will be repeated until the total simulation time is reached. Otherwise, the simulation is finished when no more input frames are available.