# Overview

**Experiment 2** is designed to act as a validation excercise for the calving algorithim in participating models with simple, well definined geometry. Due to the simplified nature of this experiment it is possible to know in advance what the expected behaviour and position of the models calving front should be. An idea of models capabilities, as well as any inherent biases, can therefore be obtained by comparing modelled calving front position to the "known" solution.

This experiment uses the circular domain described [here](https://github.com/JRowanJordan/CalvingMIP/wiki/Circular-domain), with initial conditions provided by the final steady state eachieved by Experiment 1. The rate of change of position of the calving front varies in a sinusoidal fashion for the 1000 years of the simulation. For the first 500 years the calving front position retreats before advancing in the second 500 years of the simulation. The retreat rate reaches a maximum of 300 m/a after 250 years, is zero at 500 years and then reachs a maximum advance rate of 300 m/a after 750 years. The rate of calving position change (Wv) at a given year (t) is given by;

Wv = -300*sin(2 $\times$ $\pi$ $\times$ t/1000)

with Wv positive for an advancing calving front, negative for a retreating.

# Required Results

Snapshots of all model properties described in the [results section](https://github.com/JRowanJordan/CalvingMIP/wiki/Experimental-results-and-data-formatting) on the common results grid should be provided every 100 years (including the initial conditions at time 0). We also ask that participants provide a profiles of ice thickness and velocities as well as the ice mask every year along two seperate seperate lines
* Along the larger ice shelf
* Along the smaller ice shelf













# Example Results

Example results for this experiment using the f.ETISh model are shown below.  

![Exp1_AdobeExpress](https://user-images.githubusercontent.com/101329941/203810281-c967eb21-cfed-49a4-b311-af454140709c.gif)

<figcaption align = "center"><b>Fig.1 - Calving Algorithim 1 - Ice thickness, ice speed, and thickness profiles along the magenta and cyan line profiles. </b></figcaption>



