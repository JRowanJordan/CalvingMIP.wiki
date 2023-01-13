# Overview 

**Experiment 1** is intended to provide initial conditions for future calving experiments using the [circular domain](https://github.com/JRowanJordan/CalvingMIP/wiki/Circular-domain) as well as test participating models capability to maintain a steady unchanging calving front. To this end. we spin up an ice sheet in the circular domain from no initial ice thickness to an ice sheet in steady state with a calving front located in a circular with radius 750 km from the centre of the domain. The calving front position should be maintained by imposing a calving rate that is equal and opposite to the ice velocity at the calving front, resulting in a calving front position that does not move.

Note that, in this particular experiment, we are not interested in the exact means by which this steady state condition is achieved but instead are concerned with the final steady state. For example, when using the Kori ice model to perform this experiment we first ran the model to a steady state with no imposed calving front position, allowing the model to evolve across the entire model domain. We then directly imposed a calving front in the required position, allowing the model to achieve a new steady state in line with the calving front position. Finaly, we switched to maintaining the calving front position via means of an applied calving rate rather than "hard coding" it to be in a specific location.

# Required Results

A snapshot of all model properties described in the [results section](https://github.com/JRowanJordan/CalvingMIP/wiki/Experimental-results-and-data-formatting) on the common results grid should be provided for the final, steady state ice sheet. We also ask that participants provide a profile of ice thickness and velocities as well as the ice mask along four seperate lines
* Along the line x=0
* Along the line y=0
* Along the line y=x
* Along the line y=-x

# Example Results 

Example results for this experiment using the f.ETISh model are shown below.  
![Exp1](https://user-images.githubusercontent.com/101329941/203827891-9c5f90ce-c409-4bf8-ba94-24ef560ec267.png)
