## Model description

SICOPOLIS ("SImulation COde for POLythermal Ice Sheets") is a dynamic/thermodynamic ice-sheet model that has been developed continuously since more than 25 years. It has been applied to problems of past, present and future glaciation of Greenland, Antarctica, the entire northern hemisphere, the polar ice caps of the planet Mars and others (>&nbsp;140 publications in the peer-reviewed literature). The model supports the shallow-ice, shelfy-stream and shallow-shelf approximations as well as hybrid shallow-ice&ndash;shelfy stream dynamics. Thermodynamics solvers include enthalpy, polythermal and cold-ice schemes. The model is coded in Fortran, based on a consequent ease-of-use philosophy, and it is available to the scientific community as free and open-source software ([http://www.sicopolis.net](http://www.sicopolis.net)).

## Calving implementation

Currently, SICOPOLIS only supports (1) ice-shelf calving via a prescribed threshold thickness at the front, (2) grounded marine-ice calving via a parameterization for "underwater-ice" calving ([Dunse et al. 2011](https://doi.org/10.3189/002214311796405979)), and (3) both types of calving via prescribed ISMIP6-type retreat masks ([Goelzer et al. 2020](https://doi.org/10.5194/tc-14-3071-2020), [Seroussi et al. 2020](https://doi.org/10.5194/tc-14-3033-2020)). Implementation of further calving schemes is under development.

## Experiments

### Calving Algorithm 1 (fixed calving front position)

We conduct this experiment with ice-free initial conditions, 5&nbsp;km horizontal resolution, a constant surface mass balance of 0.3&nbsp;m&nbsp;a<sup>−1</sup>, a constant surface temperature of −10°C, a geothermal heat flux of 42&nbsp;mW&nbsp;m<sup>−2</sup>, a Weertman-Budd-type sliding law with exponentially decreasing sub-melt sliding (_C_&nbsp;=&nbsp;1&nbsp;m&nbsp;a<sup>−1</sup>&nbsp;Pa<sup>−1</sup>, _p_&nbsp;=&nbsp;3, _q_&nbsp;=&nbsp;2, _γ_<sub>sms</sub>&nbsp;=&nbsp;1&nbsp;K) , hybrid shallow-ice–shelfy stream dynamics and an enthalpy method for thermodynamics.

Within the 5000 model years, the system evolves into a quasi-steady state. However, due to the thermomechanical coupling, some oscillations persist.

![thule2_05_test02_hyb_H_scaled](https://user-images.githubusercontent.com/83436345/180354800-21271001-7dc8-4a97-86a8-94e4889f229f.gif)
<figcaption>Fig. 1. Calving Algorithm 1 (fixed calving front position): Simulated ice thickness. Thick solid line: calving front, thin solid line: grounding line.</figcaption>

&nbsp;

![thule2_05_test02_hyb_vs_scaled](https://user-images.githubusercontent.com/83436345/180354844-ce879c23-0a7d-4255-b930-ffdb555a2eac.gif)
<figcaption>Fig. 2. Calving Algorithm 1 (fixed calving front position): Simulated surface velocity. Thick solid line: calving front, thin solid line: grounding line.</figcaption>

&nbsp;

<!--- ![thule2_05_test02_hyb_ser_calving_scaled](https://user-images.githubusercontent.com/83436345/180362203-9b68a37a-9424-4cb4-88f9-8a2efade1048.png)
<figcaption>Fig. 3. Calving Algorithm 1 (fixed calving front position): Simulated calving rate.</figcaption>

&nbsp; -->

![thule2_05_test02_hyb_ser_calving_animated_scaled](https://user-images.githubusercontent.com/83436345/180422192-273cf215-b677-41d6-ba9b-d3e9a1e2ca93.gif)
<figcaption>Fig. 3. Calving Algorithm 1 (fixed calving front position): Simulated calving rate.</figcaption>

