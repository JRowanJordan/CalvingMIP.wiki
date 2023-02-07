# Overview

**Experiment 5** is intended to investigate the effect of the imposition of a simple calving law on calving front position and grounding line position.
This experiment uses the steady state Thule Geometry optained from Experiment 3 for the initial conditions before applying a simple calving law, alowing the domain to reach a new steady state due to the newly imposed calving law. We have chosen a simple, thickness dependent calving law for the purpose of this experiment that will retreat the calving front below a critical thickness whilst alowing an advancing calving front above it. This will make the domain tend to a new steady state with thickness at the calving front equally the critical thickness, although the exact extent of the calving front, and the transition towards it, may well differ between models. This experiment is also intended to test the symetry of model results, with profiles of results over geometricaly idential abthymetry. We specifically do not allow grounding ice to calve in this domain, under no circumstances should grounded ice be calved. This will result in a more complex velocity field, with the choice of where exactly the velocity considered to be "at the calving front" is taken likely to have an impact on the exact pattern of calving front retreat. 

For the first 500 years of the simulation the imposed rate of calving position change varies in a sinusoidal fashion, similar to Experiment 2. The retreat rate reaches a maximum of 750 m/a after 250 years before reducing to zero at 500 years. The rate of calving position change (Wv) at a given year (t) is given by;

Cr = max(0,1+($H_c_-H)/H_c_$) $\times$ Iv;


with Wv positive for an advancing calving front, negative for a retreating. The calving rate (Cr) required to achieve this value of Wv can be deterimed from the ice velocity at the calving front (Iv) such that

Cr = Iv-Wv

with the calving rate definied as positive in the direction towards the grounding line (Cr = +100 m/a would imply that 100 horizontal metres of ice are calved per year)

For the second half of the experiment the ice front is alowed to freely advance, with no calving imposed. This is intended to sidestep any potential issues that may occur if the ice velocity were to be less than the rate of calving position advance if it followed a sinusoidal rate of advance like Experiment 2. We also do not allow the calving front to advance past its initial position to prevent any issues arising from ice advancing past the model domain boundary.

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
![Exp4](https://user-images.githubusercontent.com/101329941/213683587-53d23a6b-9f7d-4068-a0a9-aeaa753eaf2c.gif)

<figcaption align = "center"><b>Fig.1 - Experiment 4 - Ice thickness and velocities </b></figcaption>

![Exp4Series](https://user-images.githubusercontent.com/101329941/213683784-7383b525-4122-42e8-a2dc-8b077658ab53.gif)

<figcaption align = "center"><b>Fig.2 - Experiment 4 - Ice thickness along the eight experimental profiles </b></figcaption>
