# Overview 

**Experiment 1** is intended to provide initial conditions for future calving experiments using the [circular domain](https://github.com/JRowanJordan/CalvingMIP/wiki/Circular-domain) as well as test participating models capability to maintain a steady unchanging calving front. To this end. we spin up an ice sheet in the circular domain from no initial ice thickness to an ice sheet in steady state with a calving front located in a circular with radius 750 km from the centre of the domain. The calving front position should be maintained by imposing a calving rate that is equal and opposite to the ice velocity at the calving front, resulting in a calving front position that does not move.

Note that, in this particular experiment, we are not interested in the exact means by which this steady state condition is achieved but instead are concerned with the final steady state. For example, when using the Kori ice model to perform this experiment we first ran the model to a steady state with no imposed calving front position, allowing the model to evolve across the entire model domain. We then directly imposed a calving front in the required position, allowing the model to achieve a new steady state in line with the calving front position. Finaly, we switched to maintaining the calving front position via means of an applied calving rate rather than "hard coding" it to be in a specific location.

# Required Results

A snapshot of all model properties described in the [results section](https://github.com/JRowanJordan/CalvingMIP/wiki/Experimental-results-and-data-formatting) on the common results grid should be provided for the final, steady state ice sheet. We also ask that participants provide a profile of resuls along the four experimental profiles going through the domain center located at (0,0).

* Along the line x=0 (Profile A)
* Along the line y=-x (Profile B)
* Along the line y=0 (Profile C)
* Along the line y=x (Profile D)


# Example Results 

Example results for this experiment using the Kori model are shown below.  

![Exp1-IceThickness](https://user-images.githubusercontent.com/101329941/213685507-b85fa7ce-a003-4f8f-9753-bc7b09210456.png)
<figcaption align = "center"><b>Fig.1 - Steady state solution to Experiment 1. Imposed calving front position is shown in red, grounding line in white and velocity vectors in black </b></figcaption>

![Exp1-Profiles](https://user-images.githubusercontent.com/101329941/213685416-6cc4f62d-1a5a-4a01-a540-0881e53e79a6.png)
<figcaption align = "center"><b>Fig.2 - Ice thickness along the four profiles from the steady state solution to Experiment 1 </b></figcaption>

![Exp1-Profiles_Zoom](https://user-images.githubusercontent.com/101329941/213684878-e04376af-b88c-49e4-b5ea-f39e7d347e8e.png)
<figcaption align = "center"><b>Fig.3 - Ice thickness along half of thefour profiles from the steady state solution to Experiment 1 </b></figcaption>



