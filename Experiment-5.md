# Overview

**Experiment 5** is intended to investigate the effect of the imposition of a simple calving law on calving front position and grounding line position.
This experiment uses the steady state Thule Geometry optained from Experiment 3 for the initial conditions before applying a simple calving law, alowing the domain to reach a new steady state due to the newly imposed calving law. We have chosen a simple, thickness dependent calving law for the purpose of this experiment that will retreat the calving front below a critical thickness whilst alowing an advancing calving front above it. This will make the domain tend to a new steady state with thickness at the calving front equally the critical thickness, although the exact extent of the calving front, and the transition towards it, may well differ between models. This experiment is also intended to test the symetry of model results, with profiles of results over geometricaly idential abthymetry. We specifically do not allow grounding ice to calve in this domain, under no circumstances should grounded ice be calved. This will result in a more complex velocity field, with the choice of where exactly the velocity considered to be "at the calving front" is taken likely to have an impact on the exact pattern of calving front retreat. 

The calving rate (Cr) at a given point is dependent on the ice thickness (H) and a critical ice thickness ( _H<sub>c</sub>_), scaled by the ice velocity at the calving front (_Iv_) and is given by;

_C<sub>r</sub>_ = max(0,1+(_H<sub>c</sub>_-_H_)/_H<sub>c</sub>_) $\times$ _Iv_;

Given that the calving rate and ice thickness can not be negative, this gives a calving rate between 0 and two times the ice velocity at a given point depending on ice thickness.

The experiemnt should be run to steady state with **value for _H<sub>c</sub>_ of 275 m**.

# Required Results

A snapshot of ice thickness, velocities and mask on the common results grid should be provided every 100 years of simulation time (with t-0 being the steady state conditions obtained from Experiment 3). The common results grid is a regular, uniform grid of 800 km by 800 km with a resolution of 10 km centered on the middle of the domain (0,0). This gives dimensions of 161 by 161, with X and Y values ranging from -800 km to 800 km. We also ask that participants provide a profile of results every year of simulation time (with t-0 being the steady state conditions obtained from Experiment 3) approximately every 10 km along the eight experimental profiles of the Thule domain, namely;

* "Caprona A profile" for the Caprona A ice shelf between (-390 km, 0 km) and (-590 km,  450 km) 
* "Caprona B profile" for the Caprona B ice shelf between ( 390 km, 0 km) and ( 590 km,  450 km) 
* "Caprona C profile" for the Caprona C ice shelf between (-390 km, 0 km) and (-590 km, -450 km) 
* "Caprona D profile" for the Caprona D ice shelf between ( 390 km, 0 km) and ( 590 km, -450 km) 

* "Halbrane A profile" for the Halbrane A ice stream and North Tsalal ice shelf between (-150 km, 0 km) and (-150 km,  740 km) 
* "Halbrane B profile" for the Halbrane B ice stream and North Tsalal ice shelf between ( 150 km, 0 km) and ( 150 km,  740 km) 
* "Halbrane C profile" for the Halbrane C ice stream and South Tsalal ice shelf between (-150 km, 0 km) and (-150 km, -740 km) 
* "Halbrane D profile" for the Halbrane D ice stream and South Tsalal ice shelf between ( 150 km, 0 km) and ( 150 km, -740 km) 

If possible, we request that participants use this list of profile point coordinates.
[Caprona_Profiles.csv](https://github.com/JRowanJordan/CalvingMIP/files/10765806/Caprona_Profiles.csv)
[Halbrane_Profiles.csv](https://github.com/JRowanJordan/CalvingMIP/files/10765808/Halbrane_Profiles.csv)

Ice thickness should be given in units of meters, whilst velocity should be seperated into an X and Y component alligend with the results grid in units of m/a. All results should be interpolated onto the results grid in a linear fashion. Ice mask should be equal to 1 for grounded ice, 2 for floating ice, and 3 for open ocean with no ice. Results should be interpolated onto the results grid using a nearest neighbour method, such that its values are whole integers. Values of ice velocity and thickness that are in the open ocean should be set to NaN values, regardless of whether individual models utilising some manner of minimum ice thickness to represent open ocean or similar.

Results should be submitted as a NETcdf file, with naming convention of "CalvingMIP_EXPNUMBER_MODELNAME_INSTITUTION NAME.nc". For example, the results for Experiment 3 made using the Kori model by the group from Université libre de Bruxelles would be named "CalvingMIP_EXP3_Kori_ULB.nc".  A list of the required data fields is below. To aid analysis of results, please make sure that variable names are an exact match **A matlab script that correctly formats results into this format is available in the code section.** An example of correctly formatted results are available from the PROTECT data servers, access available upon request.

| NetCDF Variable name    | Description | Units | 
| ----------- | ----------- |----------- | 
| Time1 | Simulation time of yearly profiles  |  a      | 
| Time100 | Simulation time of 100 year snapshots  |  a      | 
| X  | X coordinates of results grid  | m      | 
| Y  | X coordinates of results grid  | m      | 
| VX  | X velocity  | m a<sup>-1</sup>      | 
| VY  | Y velocity  | m a<sup>-1</sup>      | 
| H  | Ice thickness | m      |
| Mask  | Ice mask  |  1 for grounded, 2 for floating, 3 for open ocean     |
|  |  |    |  |
| Caprona_A_H  |  Caprona A ice thickness| m      | 
| Caprona_A_S  | Distance from start of Caprona profile A | m      | 
| Caprona_A_VX | Caprona A X velocity | m  a<sup>-1</sup>     | 
| Caprona_A_VX | Caprona A Y velocity | m  a<sup>-1</sup>     | 
| Caprona_A_Mask | Caprona A ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 
|  |  |    |  |
| Caprona_B_H  |  Caprona B ice thickness| m      | 
| Caprona_B_S  | Distance from start of Caprona profile B | m      | 
| Caprona_B_VX | Caprona B X velocity | m  a<sup>-1</sup>     |  
| Caprona_B_VX | Caprona B Y velocity | m  a<sup>-1</sup>     | 
| Caprona_B_Mask | Caprona B ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 
|  |  |    |  |
| Caprona_C_H  |  Caprona C ice thickness| m      | 
| Caprona_C_S  | Distance from start of Caprona profile C | m      | 
| Caprona_C_VX | Caprona C X velocity | m  a<sup>-1</sup>     | 
| Caprona_C_VX | Caprona C Y velocity | m  a<sup>-1</sup>     | 
| Caprona_C_Mask | Caprona C ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 
|  |  |    |  |
| Caprona_D_H  |  Caprona D ice thickness| m      | 
| Caprona_D_S  | Distance from start of Caprona profile D | m      | 
| Caprona_D_VX | Caprona D X velocity | m  a<sup>-1</sup>     | 
| Caprona_D_VX | Caprona D Y velocity | m  a<sup>-1</sup>     | 
| Caprona_D_Mask | Caprona D ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 
|  |  |    |  |
| Halbrane_A_H  |  Halbrane A ice thickness| m      | 
| Halbrane_A_S  | Distance from start of Halbrane profile A | m      | 
| Halbrane_A_VX | Halbrane A X velocity | m  a<sup>-1</sup>     | 
| Halbrane_A_VX | Halbrane A Y velocity | m  a<sup>-1</sup>     | 
| Halbrane_A_Mask | Halbrane A ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 
|  |  |    |  |
| Halbrane_B_H  |  Halbrane B ice thickness| m      | 
| Halbrane_B_S  | Distance from start of Halbrane profile B | m      |
| Halbrane_B_VX | Halbrane B X velocity | m  a<sup>-1</sup>     |
| Halbrane_B_VX | Halbrane B Y velocity | m  a<sup>-1</sup>     | 
| Halbrane_B_Mask | Halbrane B ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 
|  |  |    |  |
| Halbrane_C_H  |  Halbrane C ice thickness| m      | 
| Halbrane_C_S  | Distance from start of Halbrane profile C | m      | 
| Halbrane_C_VX | Halbrane C X velocity | m  a<sup>-1</sup>     |
| Halbrane_C_VX | Halbrane C Y velocity | m  a<sup>-1</sup>     | 
| Halbrane_C_Mask | Halbrane C ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 
|  |  |    |  |
| Halbrane_D_H  |  Halbrane D ice thickness| m      | 
| Halbrane_D_S  | Distance from start of Halbrane profile D | m      | 
| Halbrane_D_VX | Halbrane D X velocity | m  a<sup>-1</sup>     | 
| Halbrane_D_VX | Halbrane D Y velocity | m  a<sup>-1</sup>     | 
| Halbrane_D_Mask | Halbrane D ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 

# Example Results

Example results for this experiment using the Kori model are shown below.  
![Exp5](https://user-images.githubusercontent.com/101329941/217232771-e5592aac-f82f-4343-876e-dc4ef3d0d545.gif)

<figcaption align = "center"><b>Fig.1 - Experiment 5 - Ice thickness and velocities </b></figcaption>


