In this section we describe the implementation of the different retina models that were fitted to electrophysiological recordings [1]. We will also learn how to use Python to execute COREM and to conduct simulations of a template retina script with different parameters. This can be used to pass different parameter values to COREM, for example by an optimization algorithm that needs to evaluate the retina model with different parameter combinations.

Our philosophy when designing these models has been to achieve the best tradeoff between biological complex models and simple descriptive models. In this way, those retina stages that behave linearly for certain experiments have been simplified to linear filters. Those other retina stages, e.g., bipolar cells, that show nonlinear behavior, usually dependent on their membrane potential, have been implemented as single-compartment neurons.

Another simplifications we have taken into account are that the leak term of single-compartment models has been disregarded (`Rm` = 0) and the reversal potential of ion channels is zero (`E` = 0). These simplifications are in accordance with other modeling studies. The immediate consequence is that the membrane potential of the neuron model will tend to zero when there is no input activity.    

Although model parameters have been tuned automatically by an optimization algorithm, the best fits are within a biologically plausible range. See, for example, temporal constants of the model for contrast adaptation (75.68 ms for the photoreceptor's response and 45.49 ms for the horizontal cell's filter).     

[1] Martínez-Cañada, P., Morillas, C., Pino, B., Ros, E., & Pelayo, F. A COMPUTATIONAL FRAMEWORK FOR REALISTIC RETINA MODELING. International Journal of Neural Systems. (2016)

