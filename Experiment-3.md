# Overview

**Experiment 3** is intended to provide initial conditions for future calving experiments using the [Thule domain](https://github.com/JRowanJordan/CalvingMIP/wiki/Thule-domain) as well as test participating models capability to maintain a steady unchanging calving front. To this end. we spin up an ice sheet in the Thule domain from no initial ice thickness to an ice sheet in steady state with a calving front located in a circul with radius 750 km from the centre of the domain. The calving front position should be maintained by imposing a calving rate that is equal and opposite to the ice velocity at the calving front, resulting in a calving front position that does not move. The Thule domain has at least two possible steady states depending on whether the simulation spins up from zero initial ice thickness or has a large initial ice thickness. In this case, the intended steady state is that which is achieved from zero initial ice thickness, with the ice ungrounded from the Benett underwater ridges located under the North and South Tsalal ice shelves

Note that, in this particular experiment, we are not interested in the exact means by which this steady state condition is achieved but instead are concerned with the final steady state. For example, when using the Kori ice model to perform this experiment we first ran the model to a steady state with no imposed calving front position, allowing the model to evolve across the entire model domain. We then directly imposed a calving front in the required position, allowing the model to achieve a new steady state in line with the calving front position. Finaly, we switched to maintaining the calving front position via means of an applied calving rate rather than "hard coding" it to be in a specific location.

# Required Results

A snapshot of all model properties described in the [results section](https://github.com/JRowanJordan/CalvingMIP/wiki/Experimental-results-and-data-formatting) on the common results grid should be provided for the final, steady state Thule ice sheet. We also ask that participants provide a profile of ice thickness and velocities as well as the ice mask along six seperate lines for each of the ice shelves within the domain
* Along the line between the two points (x=??,y=??) for Tsalal A
* Along the line between the two points (x=??,y=??) for Tsalal B
* Along the line between the two points (x=??,y=??) for Caprona A
* Along the line between the two points (x=??,y=??) for Caprona B
* Along the line between the two points (x=??,y=??) for Caprona C
* Along the line between the two points (x=??,y=??) for Caprona D

# Example Results

Example results for this experiment using the f.ETISh model are shown below.  
![ThuleSpin](https://user-images.githubusercontent.com/101329941/203828612-37608290-53dd-4f19-add8-84b5bdf22c62.png)
