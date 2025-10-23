# Overview

**STILL IN DEVELOPMENT**
The second phase of CalvingMIP, including Experiment 5, is still very much in development. Any feedback on the Experiment as it is currently proposed, and how to improve it, is very much welcome.

**Experiment 5** is intended to create a steady state ice shelf for use in future experiments investigating the impact of a particular calving law. For this future comparison, it is important that all models are starting from as similar initial conditions as possible. In particular, the steady state calving front position should be as similar as possible between different models and different calving laws. We acknowledge that this may be easier said in theory than it is in practice to do. 

**Experiment 5** uses the same initial conditions as the steady state, final conditions of **Experiment 3**. Whilst **Experiment 3** maintained a calving front that was fixed in time with a calving rate prescribed to do so, throughout **Experiment 5** the calving rate is determined by a calving law which will evolve and change in time in line with the evolution of the ice sheet. It is assumed that, no matter which calving law is applied, eventually the ice front will reach a steady state position. The experiment is to be run for as long as it take to reach this steady state configuration. All other model parameters, with the exception of the use of calving law, are to be the same as previously described in **Experiment 3**. Instead of a precise location for the calving front location, we instead specify a target area. For each ice shelf in the Thule domain, the target areas are listed below with coordinates given in km relative to the domain origin.


* North Tsalal Ice Shelf - The area between a line extending from (-500, 650) to (500, 650) and a line extending from (-500, 575) to (500, 575)
* South Tsalal Ice Shelf - The area between a line extending from (-500, -650) to (500, -650) and a line extending from (-500, -575) to (500, -575)
* Caprona A Ice Shelf - The area between a line extending from (-425, 335) to (-650, 185) and a line extending from (-425, 285) to (-650, 135)
* Caprona B Ice Shelf - The area between a line extending from (425, 335) to (650, 185) and a line extending from (425, 285) to (650, 135)
* Caprona C Ice Shelf - The area between a line extending from (-425, -335) to (-650, -185) and a line extending from (-425, -285) to (-650, -135)
* Caprona D Ice Shelf - The area between a line extending from (425, -335) to (650, -185) and a line extending from (425, -285) to (650, -135)

#Calving Laws

The exact calving laws to be investigated, and which are required or optional for participation, is still an open question. At present, I am proposing that all models must perform **Experiment 5** and **Experiment 6** with the simple, thickness dependent calving law described below. They are then free to, and strongly encouraged to, repeat the experiments with which ever calving laws have been implemented in their own models.

The calving rate (Cr) at a given point is dependent on the ice thickness (H) and a critical ice thickness ( _H<sub>c</sub>_), scaled by the ice velocity at the calving front (_Iv_) and is given by;

_C<sub>r</sub>_ = max(0,1+(_H<sub>c</sub>_-_H_)/_H<sub>c</sub>_) $\times$ _Iv_;

Given that the calving rate and ice thickness can not be negative, this gives a calving rate between 0 and two times the ice velocity at a given point depending on ice thickness. A calving front that is thinner than the critical thickness will retreat, whilst one that is thicker will advance.

#Example results 

The following results were obtained using the Úa ice model, with _H<sub>c</sub>_ = 375m. The target area for steady state ice front position is shown in red.



![Exp_5](https://github.com/user-attachments/assets/7f4455ee-bd5d-40c3-90e5-3b2f6f416685)







