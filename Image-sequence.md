```python
retina.Input('sequence',{'path_to_seq'})
```

* Parameters: 
 * `path_to_seq`: directory that contains the image sequence or a single file that includes a sequence of images, as in the case of .inr file format.

In the case the former one, it reads in alphabetical order all images in directory `path_to_seq` (this path can be absolute or relative). Simulation parameter `NRepetitions` (time in ms every image is shown) sets the frame rate of the video sequence. For example, a frame rate of 10 frames/s is indicated by:
 
```python
retina.NRepetitions('100')
```

 