```python
retina.Input('streaming', 'tcp://passive:port_number', {'InputFramePeriod','period', 'SkipNInitFrames', 'frames', 'RepeatLastFrame', 'repeat'})
```

* Parameters: 
 * `port_number`: must be a number between 1 and 65535, corresponding to a network port available to be open by COREM in the computer.
 * `period`: a new frame will be supplied to the retina each `period` milliseconds. 
 * `frames`: the number of frames to be discarded from the beginning.
 * `repeat`: if this parameter is different from 0, the last frame before the connection is interrupted will be repeated until the total simulation time is reached. Otherwise, the simulation is finished when the connection is closed by the other program.

This command will obtain the retina input through a TCP connection. During simulation initialization COREM will open the specified port and wait for a second program to establish a connection to the specified port. This second program must send the input frames in PNG format through this connection without any custom delimiter. When COREM receives the first frame determines its size and set the retina size accordingly, then the simulation is started. After receiving and processing a frame COREM waits for the next one until the connection is interrupted or the simulation end time is reached. COREM will feed the streaming frames to the retina depending on the other input parameter values. These other parameter values are optional and specified in a block.