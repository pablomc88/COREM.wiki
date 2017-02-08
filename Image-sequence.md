```python
retina.Input('sequence',{'path_to_seq'},{'InputFramePeriod','X'})
```

* Parameters: 
 * `path_to_seq`: directory that contains the image sequence or a single video file (.inr file format).
 * `X`: time in ms every image is shown. It sets the frame rate of the video sequence. For example, a frame rate of 10 frames/s is indicated by X = 100

To create a inr file, go to folder `tools` and run Matlab function `avi2inr`:

* `avi2inr(filename, fps_mult, last_input_frame)`: opens `filename.avi` and creates a `filename.inr` file. `fps_mult` indicates how many (linearly interpolated) output frames will be created from each input frame. `last_input_frame` indicates now many input frames will be read (and saved). The outut video will contain aproximately `fps_mult` * `last_input_frame frames`.

Example to create `movie.inr` from `movie.avi` with same frame rate and approximate length:

* `avi2inr('movie',1,Inf)`

COREM can also obtain the input frames through a network connection (TCP socket) so that the input stream can be continuous and processed in real time. In this way COREM waits for another program to establish a network connection, and once established the other program transmits a sequence of images in PNG format.