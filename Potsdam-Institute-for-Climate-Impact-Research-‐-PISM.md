## Model description

PISM ("The Parallel Ice Sheet Model", [http://www.pism.io](http://www.pism.io)) in an open-source finite-difference model (see [github.com/pism/pism](https://github.com/pism/pism)), which is thermomechanically coupled and polythermal. It solves for a hybrid shallow-ice&ndash;shelfy stream stress balance (now also finite-element Blatter-solver available), and has been applied to the Greenland and Antarctic Ice Sheets and ice shelves, but also to the Northern Hemisphere ice sheets in glacial-cycle simulations and projections ([more than 170 publications in the peer-reviewed literature](https://www.pism.io/publications)). PISM is coded in C++ and scales well for parallel high resolution simulations on High Performance Computers. It provides several options for ocean melt and calving parameterizations.

## Calving implementation

PISM supports (1) ice shelf calving dependent on critical horizontal strain-rate conditions near the front, the so called "Eigencalving" ([Levermann et al., 2012](https://doi.org/10.5194/tc-6-273-2012), [Albrecht and Levermann, 2014](https://doi.org/10.1016/j.epsl.2014.02.034)), (2) ice-shelf calving via a prescribed threshold thickness at the front ([Albrecht et al., 2011](https://doi.org/10.5194/tc-5-35-2011)) or (3) via prescribed ISMIP6-type retreat masks ([Goelzer et al. 2020](https://doi.org/10.5194/tc-14-3071-2020), [Seroussi et al. 2020](https://doi.org/10.5194/tc-14-3033-2020)). For outlet glaciers also (4) a stress-based calving law is availbale ([Morlighem et al., 2016](https://doi.org/10.1002/2016GL067695), [Aschwanden et al., 2019](https://doi.org/10.1126/sciadv.aav9396)). Calving front motion is treated in PISM on a sub-grid scale ([Albrecht et al., 2011](https://doi.org/10.5194/tc-5-35-2011), [Winkelmann et al., 2011](https://doi.org/10.5194/tc-5-715-2011)), where ice thickness in partially filled grid cells is balanced by terminal ice velocity and calving fluxes.

## Capability checks

The partially-filled grid cell approach in PISM avoids numerical diffusion of the calving front ice thickness and a proper application of the stress boundary condition, but it requires a threshold ice thickness at which a grid cell can be considered as "fully filled". For ice shelf margins this threshold ice thickness is determined as average over all neighboring ice grid cells. This may imply overestimation, as ice shelf ice thickness tends to decrease downstream, but for rather small surface gradients, this seems to be an adequate guess. See example results for ice shelf advance and retreat with PISM in a MISMIP2d flowline setup ([Pattyn et al., 2012](https://doi.org/10.5194/tc-6-573-2012)), as shown below.

![PISM-sh1_AdobeExpress](http://www.pik-potsdam.de/~albrecht/pism_calvingmip/mismip_geometry_iceshelf2.gif)

<figcaption align = "center"><b>Fig.1 - Ice shelf front advance and retreat in MISMIP2d-setup:</b> The semi-analytical solution is indicated in light grey (Theory), PISM results in blue, bedrock slope black dashed, sea level red dotted, vertical lines of grounding line and calving front position (dashdotted). Blue dot indicates threshold surface elevation in partially-filled grid cell. Ice beyond 1750km is cut off. 
Calving rate is linearly increasing and balances the semi-analytical ice flow at around 1300km distance. The theoretical calving front position (grey) has been intergrated for over the time elapsed and according to the difference between ice velocity and calving rate.
PISM uses 1-yr time steps in this simulation and 12km horizontal resolution, in isothermal mode without grounding line interpolation.</figcaption>


<!---
For outlet glacier termini (when the average ice thickness exceeds the difference between average surface elevation and local bed elevation) PISM assumes that the average surface elevation in partially-filled grid cells should be maintained downstream, similar to the ice shelf case.
-->
