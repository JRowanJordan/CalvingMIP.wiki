# Sliding Law
We reccomend that all participants use a Weertman style sliding law, such that the basal sliding velocity, _u<sub>b</sub>_, is given by:

_u<sub>b</sub>_ = C $\tau$<sub>b</sub><sup>m</sup>

where C is the basal slipperiness and $\tau$<sub>b</sub> the basal shear stress with its corresponding exponent _m_.

# Calving algorithim implementation
We deliberately do not specify the exact details of how participating models implement ice shelf calving. The initial three Experiments use calving rates that are defined as a calving front position change over time. Models may chose to implement this as a calving front position that changes every time step, a calving front position that evolves at fixed intervals or somee other implementation. We leave this as a free choice for participating models but do require a detailed description of how exactly calving is implemented in each participating model.

# Physical constants
Experimental variables to be used throughout CalvingMIP experiments are shown below. It should be assumed that all experiments use the following parameters unless specified within the individual experiment description. If, for whatver reason, a model requires different values than those listed this should be noted with the submission of results.

| Variable     | Description | Units |
| ----------- | ----------- |----------- |
| _g = 9.81_     | gravitational acceleration      | m s<sup>-2</sup>      |
| _a<sub>s</sub>_ =0.3   | Surface mass balance       | m s<sup>-1</sup>       |
| _a<sub>b</sub>_ = 0      | Basal mass balance       | m s<sup>-1</sup>     |
| $\rho$<sub>i</sub> = 917  | Ice density        | kg m <sup>-3</sup>     |
| $\rho$<sub>o</sub> = 1028    | Sea water density       | kg m <sup>-3</sup>       |
| _A_ = 2.9377 $\times$ 10 <sup>-2</sup>  | Ice rate factor        | kPa <sup>-3</sup> a<sup>-1</sup>    |
| _n_ = 3     | Flow law stress exponent       |       |
| _C_ = 0.001   | Basal slipperiness        | m a <sup>-1</sup> kPa<sup>-3</sup>       |
| _m_ = 3     | Sliding law stress exponent       |      |
| s2a = 31556926 | Seconds in a year        | seconds      |


