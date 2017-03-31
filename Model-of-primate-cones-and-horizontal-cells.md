Model of primate cones and horizontal cells adapted from the model by van Hateren [1]. This example (**script vanHateren_cones.py** in **Retina_scripts**) shows the response of the model to a a 100-ms step of contrast 2 at a background illuminance of 100 td (see Fig. 6 in [1]).

[1] **van Hateren, Hans. "A cellular and molecular model of response kinetics and adaptation in primate cones and horizontal cells." Journal of vision 5.4  (2005): 5-5.**

I recommend to use the following Python script to execute it:

```python
import matplotlib.pyplot as plt
import numpy
import sys
import os

### root path ###
root = "/home/pablo/Desktop/COREM_v2/COREM/"
tstart = 400

# run simulation
call = "./corem Retina_scripts/vanHateren_cones.py"
os.system(call)

# return simulated values
cnt = True

try:
	tmp = numpy.float64(numpy.loadtxt(root+'results/_output_multimeter.txt'))
	cnt = False
except IOError:
	cnt = True

if(cnt==False):
	tmp = tmp[tstart:]

plt.plot(tmp)
plt.xlabel('Time (ms)')
plt.ylabel('Vm (mV)')
plt.show()
```