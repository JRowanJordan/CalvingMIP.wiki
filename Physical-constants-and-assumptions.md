To allow for a more accurate comparison between different numerical models a common framework for physical constants and assumptions is required. We would greatly apprecciate it if all participating models could use the following, however, if, for whatever reason, a model is unable to do so we still welcome their participation and contribution but would greatly appreciate if they could clearly state where and how their particular model framework differs from what we describe below.

# Calving algorithim implementation
We deliberately do not specify the exact details of how participating models implement ice shelf calving. Comparing the effect of different models numerical implmentation of calving is, after all, one of the main aims of CalvingMIP. Phase 1 Experiments do require that participating models are able to implement calving rates that are defined in terms of horizontal meters of ice removed per year. Models may chose to implement this as a calving front position that changes every time step, a calving front position that evolves at fixed intervals or some other implementation. We leave this as a free choice for participating models but do require a detailed description of how exactly calving is implemented in each participating model. Further Experimental phases may place other requirements upon how calving is implemented within models, such as the ability to use a particular calving law, but this will be clearly noted in experimental descriptions.

# Model resolution 
We do not specify spatial model resolution, and leave this as a free choice for participating models. We do expect participants to be confidant that their results would converge with increased resolution, and to perform any required tests to make this so.

# Time step
Similiarly to model resolution. we do not prescribe a required time step beyond participants being confident that their results have converged and would nto see significantly different results using a smaller time step.

# Sliding Law
We reccomend that all participants use a Weertman style sliding law, such that the basal sliding velocity, _u<sub>b</sub>_, is given by:

_u<sub>b</sub>_ = C $\tau$<sub>b</sub><sup>m</sup>

where C is the basal slipperiness and $\tau$<sub>b</sub> the basal shear stress with its corresponding exponent _m_.

# Physical constants
Experimental variables to be used throughout CalvingMIP experiments are shown below. It should be assumed that all experiments use the following parameters unless specified within the individual experiment description. If, for whatver reason, a model requires different values than those listed this should be noted with the submission of results.

| Variable     | Description | Units |
| ----------- | ----------- |----------- |
| _g = 9.81_     | gravitational acceleration      | m s<sup>-2</sup>      |
| _a<sub>s</sub>_ =0.3   | Surface mass balance       | m s<sup>-1</sup>       |
| _a<sub>b</sub>_ = 0      | Basal mass balance       | m s<sup>-1</sup>     |
| $\rho$<sub>i</sub> = 917  | Ice density        | kg m <sup>-3</sup>     |
| $\rho$<sub>o</sub> = 1028    | Sea water density       | kg m <sup>-3</sup>       |
| _A_ = 2.9377 $\times$ 10 <sup>-9</sup>  | Ice rate factor        | kPa <sup>-3</sup> a<sup>-1</sup>    |
| _n_ = 3     | Flow law stress exponent       |       |
| _C_ = 0.001   | Basal slipperiness        | m a <sup>-1</sup> kPa<sup>-3</sup>       |
| _m_ = 3     | Sliding law stress exponent       |      |
| s2a = 31556926 | Seconds in a year        | seconds      |


