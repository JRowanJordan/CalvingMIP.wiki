# Overview

**Experiment 5** is intended to investigate the effect of the imposition of a simple calving law on calving front position and grounding line position.
This experiment uses the steady state Thule Geometry optained from Experiment 3 for the initial conditions before applying a simple calving law, alowing the domain to reach a new steady state due to the newly imposed calving law. We have chosen a simple, thickness dependent calving law for the purpose of this experiment that will retreat the calving front below a critical thickness whilst alowing an advancing calving front above it. This will make the domain tend to a new steady state with thickness at the calving front equally the critical thickness, although the exact extent of the calving front, and the transition towards it, may well differ between models. This experiment is also intended to test the symetry of model results, with profiles of results over geometricaly idential abthymetry. We specifically do not allow grounding ice to calve in this domain, under no circumstances should grounded ice be calved. This will result in a more complex velocity field, with the choice of where exactly the velocity considered to be "at the calving front" is taken likely to have an impact on the exact pattern of calving front retreat. 

The calving rate (Cr) at a given point is dependent on the ice thickness (H) and a critical ice thickness ( _H<sub>c</sub>_), scaled by the ice velocity at the calving front (_Iv_) and is given by;

_C<sub>r</sub>_ = max(0,1+(_H<sub>c</sub>_-_H_)/_H<sub>c</sub>_) $\times$ _Iv_;

Given that the calving rate and ice thickness can not be negative, this gives a calving rate between 0 and two times the ice velocity at a given point depending on ice thickness.

The experiemnt should be run to steady state with **value for _H<sub>c</sub>_ of 275 m**.

# Required Results

A snapshot of all model properties described in the [results section](https://github.com/JRowanJordan/CalvingMIP/wiki/Experimental-results-and-data-formatting) on the common results grid should be provided every 100 years of simulatione time, with the initial conditions at time 0 included. We also ask that participants provide a profile of ice thickness and velocities as well as the ice mask every year of simulation time (with initial conditions provided at time = 0) along the eight seperate results profiles seperate lines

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
![Exp5](https://user-images.githubusercontent.com/101329941/217232771-e5592aac-f82f-4343-876e-dc4ef3d0d545.gif)

<figcaption align = "center"><b>Fig.1 - Experiment 5 - Ice thickness and velocities </b></figcaption>


