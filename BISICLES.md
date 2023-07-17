# Model Description

# Calving Implementation

BISICLES employs a pseudo-volume-of-fluid (pseudo-VOF) method to capture the location of the calving front. 
VOF methods store a cell-centered volume fraction (in this case an ice area fraction) $f(x,y,t) \in [0,1] $ 
in addition to the usual fluid quantities (velocity, etc). A cell is considered ice filled when $f = 1$, 
empty when $f = 0$, and partly ice filled when $0 < f < $. The area fraction evolves over time
according to the non-conservative advection equation

$\frac{\partial f}{\partial t} +   \vec{v} \cdot \vec{\nabla} f = 0 $

where 

$\vec{v} = \vec{u} - \vec{c}$ 

$\vec{u}$ is the horizontal ice velocity, $\vec{c}$ is the calving vector (i.e the calving rate with
a chosen direction) and $\vec{\nabla}$ is the horizontal gradient operator. Models that employ level
set methods (e.f Kori und Ua) solve the same equation: the difference is in the assumed meaning of $f$.
The VOF approach works well for BISICLES because it allows the model to define a cell-centered ice loss rate, 
based on the difference in $f$ between free advance ($\vec{c} = 0$) and advance/retreat with calving
($\vec{c} \neq 0$), and an effective thickness $h/f$ for use in calving laws, where $h$, the mean ice 
thickness in a cell, is the conserved quantity representing ice thickness.

<b> Fig. 1: BISICLES ice fraction field showing the narrow calving zone (0 < f < 1, left) and
cell average ice loss (right) </b>
<img src="https://github.com/JRowanJordan/CalvingMIP/assets/8437501/02975a2c-52a2-4fed-bd85-d4ee6e24c9c2"
alt="BISICLES ice fraction field showing the narrow calving zone where 0 < f < 1" width="320" title="Ice area fraction">
<img src="https://github.com/JRowanJordan/CalvingMIP/assets/8437501/f648887f-2b22-4655-bf19-e6d0b750e0aa"
alt="BISICLES per-cell mean ice loss rate (m/a)" width="320" title="Ice area fraction">

A true VOF method (Hirt and Nichols, 1981) is concerned with maintaining a sharp front at the resolution of the mesh: roughly speaking, it ensures 
that part-filled cells are adjacent to only full or empty cells. The pseudo-VOF method employed by BISICLES 
relaxes this requirement, relying on a higher-order numerical advection scheme to maintain a narrow calving zone 
(as opposed to a sharp calving front). Figure 1 shows an example ice area fraction field during CalvingMIP experiment 4, showing the calving zone smeared over a  few 625 m wide cells.

 



# Capability Checks

## Ramp experiments

These experiments are '1D' versions of Dome Experiments 1 and 2. The model domain is 2D but varies only in $x$, with 
bed elevation $b(x,y) = 900 - 1100  x/(8 \times 10^5)$.  

### Ramp spinup (expt 1)

The spinup experiment requires the model to approach equilibrium with a calving front at $x = X = 750{\rm km}$. The calving rate $c$
is set so that $c < |u|$ when $x < R$ and $c > |u|$ when $x > R$.
In the siumulation below, the calving front reaches 750 km within 1000 years, while the ice volume grows more slowly.
   
![bike-pseudoVOF-calvmip_exp1](https://github.com/JRowanJordan/CalvingMIP/assets/8437501/715546de-1a1a-42b6-8ba9-5ebb431097ff)

### Ramp retreat/advance cycle (expt 2)

Ramp expt 2 experiment starts from the final state of ramp expt 2. It uses the calving rate from Dome Experiment 2, which drives the calving
from from 750 km to around 650 km then allows it to return. We expect the following

1. The calving zone should retreat and advance, bracketing the intended calving front.
2. No change in ice velocity or thickness upstream from the front
  
![bike-pseudoVOF-calvmip_exp4](https://github.com/JRowanJordan/CalvingMIP/assets/8437501/bc19e584-e09b-410d-8165-6379c4030690)

## Thule experiments

The CalvingMIP Thule experiments 3 and 4 (4 in particular) involve both calving front and grounding line migration.
The image below shows a 2000-year simulation including both experiment 3 (steady state, $ 0 < t < 1000$) followed 
by experiment 4 (calving front retreat imposed for 500 years, followed by free advance to a radius of 750 km). 
Grounding line retreat is most clearly visible when the grounded area  is plotted against time.

<img src="https://github.com/JRowanJordan/CalvingMIP/assets/8437501/9c48f7f5-7684-4127-a23b-aab78d8ec185" 
title="Experiments 3 and 4" alt="BISICLES ice thickness and velocity snapshots, and grounded and total ice area time series,
in CalvingMIP experiments 3 and 4" width="640">

Running the simulation 4 times, with finest mesh resolution $\Delta x_{\rm min} \in {5,2.5,1.25,0.625}$ km,
we see that calving front retreat and advance (left panel) does not depend strongly on the mesh. Grounding 
line retreat and advance (right panel) shows stronger mesh dependence, though even the coarsest mesh
capture the majority of the behaviour seen in the finest mesh case. The grounding line time series 
(or rather, its square root, to represent grounding line migration in familiar units of length) shows
a clear pattern of convergence with mesh refinement.

<img src="hhttps://github.com/JRowanJordan/CalvingMIP/assets/8437501/e18773fb-a782-4829-9670-0e79717ff0ca"
title="Resolution dependence of Experiments 3 and 4" 
alt="BISICLES grounded and total ice area time series,
in CalvingMIP experiments 3 and 4, with finest mesh resolution vary from from 5km to 625m" width="640">


