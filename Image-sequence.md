```python
retina.Input('sequence',{'path_to_seq'},{'InputFramePeriod','X'})
```

* Parameters: 
 * `path_to_seq`: directory that contains the image sequence or a single video file (.inr file format).
 * `X`: Number of 

In the case the former one, it reads in alphabetical order all images in directory `path_to_seq` (this path can be absolute or relative). Simulation parameter `NRepetitions` (time in ms every image is shown) sets the frame rate of the video sequence. For example, a frame rate of 10 frames/s is indicated by:
 
```python
retina.NRepetitions('100')
```

To create a inr file, go to folder `tools` and run Matlab function `avi2inr`:

* `avi2inr(filename, fps_mult, last_input_frame)`: opens `filename.avi` and creates a `filename.inr` file. `fps_mult` indicates how many (linearly interpolated) output frames will be created from each input frame. `last_input_frame` indicates now many input frames will be read (and saved). The outut video will contain aproximately `fps_mult` * `last_input_frame frames`.

Example to create `movie.inr` from `movie.avi` with same frame rate and approximate length:

* `avi2inr('movie',1,Inf)`
