# Overview

**Experiment 3** is intended to provide initial conditions for future calving experiments using the [Thule domain](https://github.com/JRowanJordan/CalvingMIP/wiki/Thule-domain) as well as test participating models capability to maintain a steady unchanging calving front. To this end. we spin up an ice sheet in the Thule domain from no initial ice thickness to an ice sheet in steady state with a calving front located in a circul with radius 750 km from the centre of the domain. The calving front position should be maintained by imposing a calving rate that is equal and opposite to the ice velocity at the calving front, resulting in a calving front position that does not move. The Thule domain has at least two possible steady states depending on whether the simulation spins up from zero initial ice thickness or has a large initial ice thickness. In this case, the intended steady state is that which is achieved from zero initial ice thickness, with the ice ungrounded from the Benett underwater ridges located under the North and South Tsalal ice shelves

Note that, in this particular experiment, we are not interested in the exact means by which this steady state condition is achieved but instead are concerned with the final steady state. For example, when using the Kori ice model to perform this experiment we first ran the model to a steady state with no imposed calving front position, allowing the model to evolve across the entire model domain. We then directly imposed a calving front in the required position, allowing the model to achieve a new steady state in line with the calving front position. Finaly, we switched to maintaining the calving front position via means of an applied calving rate rather than "hard coding" it to be in a specific location.

# Required Results

A snapshot of all model properties described in the [results section](https://github.com/JRowanJordan/CalvingMIP/wiki/Experimental-results-and-data-formatting) on the common results grid should be provided for the final, steady state Thule ice sheet. We also ask that participants provide a profile of ice thickness and velocities as well as the ice mask along the eight experimental profiles described in the Thule domain setup, namely;

* "Caprona A profile" for the Caprona A ice shelf between (-390 km, 0 km) and (-590 km,  450 km) 
* "Caprona B profile" for the Caprona B ice shelf between ( 390 km, 0 km) and ( 590 km,  450 km) 
* "Caprona C profile" for the Caprona C ice shelf between (-390 km, 0 km) and (-590 km, -450 km) 
* "Caprona D profile" for the Caprona D ice shelf between ( 390 km, 0 km) and ( 590 km, -450 km) 

* "Halbrane A profile" for the Halbrane A ice stream and North Tsalal ice shelf between (-150 km, 0 km) and (-150 km,  740 km) 
* "Halbrane B profile" for the Halbrane B ice stream and North Tsalal ice shelf between ( 150 km, 0 km) and ( 150 km,  740 km) 
* "Halbrane C profile" for the Halbrane C ice stream and South Tsalal ice shelf between (-150 km, 0 km) and (-150 km, -740 km) 
* "Halbrane D profile" for the Halbrane D ice stream and South Tsalal ice shelf between ( 150 km, 0 km) and ( 150 km, -740 km) 

# Example Results

Example results for this experiment using the Kori model are shown below.  
![Exp3Snapshot](https://user-images.githubusercontent.com/101329941/213682741-2ecdb6af-c5a4-493a-b363-cf952e0ff6ba.png)

<figcaption align = "center"><b>Fig.1 - Ice thickness and velocities from the steady state solution to Experiment 3 </b></figcaption>

![ThuleProfiles](https://user-images.githubusercontent.com/101329941/213682708-88bc3f40-9879-4322-bee2-85a7a1c4e7ea.png)

<figcaption align = "center"><b>Fig.2 - Ice thickness along the eight profiles from the steady state solution to Experiment 3 </b></figcaption>
