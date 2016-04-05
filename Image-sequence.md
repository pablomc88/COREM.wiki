```python
retina.Input('sequence',{'path_to_seq'})
```

* Parameters: 
 * `path_to_seq`: directory that contains the image sequence

Read in alphabetical order all images in directory `path_to_seq` (this path can be absolute or relative). Simulation parameter `NRepetitions` (time in ms every image is shown) sets the frame rate of the video sequence. For example, a frame rate of 10 frames/s is indicated by:
 
```python
retina.NRepetitions('100')
```

 