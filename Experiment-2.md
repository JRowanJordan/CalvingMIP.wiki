# Overview

**Experiment 2** is intended to act as a validation test where models can demonstrate their ability to both retreat and advance a circular calving front a given rate in a controlled, spatially symetrical fashion. We use the steady state solution obtained from Experiment 1 in the circular domain as the initial condition for this experiment, with the initial calving front position located a distance of 750 km from the centre of the domain. For the first half of the experiment the calving front will be made to retreat, before advancing during the second half of the experiment and reaching a final position that is the same as its initial position by the end of the simulation.

To achieve a particular rate of position change in the calving front we impose a calving rate suche that the difference between this imposed calving rate and the ice velocity at the calving front is equal to the desired rate of change in calving front position. For this experiment we seek to simulate a calving front thats rate of change of position varies in a sinusoidal fashion for the 1000 years of the simulation. For the first 500 years the calving front position retreats before advancing in the second 500 years of the simulation. The retreat rate reaches a maximum of 300 m/a after 250 years, is zero at 500 years and then reachs a maximum advance rate of 300 m/a after 750 years. The rate of calving position change (Wv) at a given year (t) is given by;

Wv = -300*sin(2 $\times$ $\pi$ $\times$ t/1000)

with Wv positive for an advancing calving front, negative for a retreating. The calving rate (Cr) required to achieve this value of Wv can be deterimed from the ice velocity at the calving front (Iv) such that

Cr = Iv-Wv

with the calving rate definied as positive in the direction towards the ground line (Cr = +100 m/a would imply that 100 horizontal metres of ice are calved per year)

This experiment has been deliberately chosen to test a number of aspects of implementing a calving front within one experiment where the simulated results can be easily compared to the expected result. This experiment will test models capabilities to not only retreat a calving front but also alow it to advance again. The calving rate has also been deliberately chosen to vary in time and thus not be a neat multiple of model grid resolution. This will require participating models to consider a method for tracking the position of the calving front at the sub grid scale to accurately track its position over time. The rate of advance has also been chosen to be less than the ice velocity at the calving front, as having the calving front advancing quicker than the ice at the calving front would be unphysical. By specifying a perfect circle that contracts and expands in time as the calving front boundary we also test model symetry when utilising discrete grids or meshes.


# Required Results

A snapshot of all model properties described in the [results section](https://github.com/JRowanJordan/CalvingMIP/wiki/Experimental-results-and-data-formatting) on the common results grid should be provided every 100 years of simulatione time, with the initial conditions at time 0 included. We also ask that participants provide a profile of ice thickness and velocities as well as the ice mask every year of simulation time (with initial conditions provided at time = 0) along four seperate line profiles.

* Along the line y=0 (Profile 1)
* Along the line y=-x (Profile 2)
* Along the line x=0 (Profile 3)
* Along the line y=x (Profile 4)


# Example Results

Example results for this experiment using the Kori model are shown below.  

![Exp2](https://user-images.githubusercontent.com/101329941/213685740-da39d54f-f2f2-497e-8599-99b80b45292d.gif)
<figcaption align = "center"><b>Fig.1 - Experiment 2 - Ice thickness and velocities </b></figcaption>

![Exp2Series](https://user-images.githubusercontent.com/101329941/213685966-0c9c0603-02a4-4aa0-a812-8352550c21fa.gif)
<figcaption align = "center"><b>Fig.2 - Experiment 2 - Ice thickness along the profile lines in the circular domain. </b></figcaption>

![Exp2SeriesZoom](https://user-images.githubusercontent.com/101329941/213686006-07541eb3-276a-405a-bc6c-8ef6e506c63c.gif)
<figcaption align = "center"><b>Fig.2 - Experiment 2 - Ice thickness along the half-profile lines in the circular domain. </b></figcaption>






