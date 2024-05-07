# Overview

**STILL IN DEVELOPMENT**
The exact value of critical ice thickness to be used in this experiment is still undergoing discussion, as models with different ice thickness from their steady states will have a different response to this thickness dependent calving calving law.


**Experiment 5** is intended to investigate the effect of the imposition of a simple calving law on calving front position and grounding line position.
This experiment uses the steady state Thule Geometry optained from Experiment 3 for the initial conditions before applying a simple calving law, allowing the domain to reach a new steady state due to the newly imposed calving law. We have chosen a simple, thickness dependent calving law for the purpose of this experiment that will retreat the calving front below a critical thickness whilst alowing an advancing calving front above it. This will make the domain tend to a new steady state with thickness at the calving front equally the critical thickness, although the exact extent of the calving front, and the transition towards it, may well differ between models. This experiment is also intended to test the symetry of model results, with profiles of results over geometricaly idential abthymetry. We specifically do not allow grounding ice to calve in this domain, under no circumstances should grounded ice be calved. This will result in a more complex velocity field, with the choice of where exactly the velocity considered to be "at the calving front" is taken likely to have an impact on the exact pattern of calving front retreat. 

The calving rate (Cr) at a given point is dependent on the ice thickness (H) and a critical ice thickness ( _H<sub>c</sub>_), scaled by the ice velocity at the calving front (_Iv_) and is given by;

_C<sub>r</sub>_ = max(0,1+(_H<sub>c</sub>_-_H_)/_H<sub>c</sub>_) $\times$ _Iv_;

Given that the calving rate and ice thickness can not be negative, this gives a calving rate between 0 and two times the ice velocity at a given point depending on ice thickness.

The experiemnt should be run to steady state with **value for _H<sub>c</sub>_ of 275 m**.

# Required Results

For the first 1000 years of simulation time we ask that participants provide the following results at the time intervals specified. After the first 1000 years we would like participants to continue the simulation to steady state if possible, but to prevent unwieldy file sizes at this point we leave the sample rate to the participants discretion. If there are minimal changes occurring, then a sample rate of every 1000 years would be acceptable for all results. In this case, Time1 should reflect the time of profiles and calving property snapshots and Time100 that of 2d fields.

A snapshot of ice thickness, velocities and mask on the common results grid should be provided every 100 years of simulation time (with t-0 being the steady state conditions obtained from Experiment 3). The common results grid is a regular, uniform grid of 800 km by 800 km with a resolution of 5 km centered on the middle of the domain (0,0). This gives dimensions of 321 by 321, with X and Y values ranging from -800 km to 800 km. We also ask that participants provide a profile of results every year of simulation time (with t-0 being the steady state conditions obtained from Experiment 3) approximately every 10 km along the eight experimental profiles of the Thule domain, namely;

* "Caprona A profile" for the Caprona A ice shelf between (-390 km, 0 km) and (-590 km,  450 km) 
* "Caprona B profile" for the Caprona B ice shelf between ( 390 km, 0 km) and ( 590 km,  450 km) 
* "Caprona C profile" for the Caprona C ice shelf between (-390 km, 0 km) and (-590 km, -450 km) 
* "Caprona D profile" for the Caprona D ice shelf between ( 390 km, 0 km) and ( 590 km, -450 km) 

* "Halbrane A profile" for the Halbrane A ice stream and North Tsalal ice shelf between (-150 km, 0 km) and (-150 km,  740 km) 
* "Halbrane B profile" for the Halbrane B ice stream and North Tsalal ice shelf between ( 150 km, 0 km) and ( 150 km,  740 km) 
* "Halbrane C profile" for the Halbrane C ice stream and South Tsalal ice shelf between (-150 km, 0 km) and (-150 km, -740 km) 
* "Halbrane D profile" for the Halbrane D ice stream and South Tsalal ice shelf between ( 150 km, 0 km) and ( 150 km, -740 km) 

For example, the results from Kori uses the following points 
[Circle_Profiles.csv](https://github.com/JRowanJordan/CalvingMIP/files/11051335/Circle_Profiles.csv)

Ice thickness should be given in units of meters, whilst velocity should be seperated into an X and Y component alligend with the results grid in units of m/a. All results should be interpolated onto the results grid in a linear fashion. Ice mask should be equal to 1 for grounded ice, 2 for floating ice, and 3 for open ocean with no ice. Results should be interpolated onto the results grid using a nearest neighbour method, such that its values are whole integers. Values of ice velocity and thickness that are in the open ocean should be set to NaN values, regardless of whether individual models utilising some manner of minimum ice thickness to represent open ocean or similar.

Results should be submitted as a NETcdf file, with naming convention of "CalvingMIP_EXPNUMBER_MODELNAME_INSTITUTION NAME.nc". For example, the results for Experiment 1 made using the Kori model by the group from Université libre de Bruxelles would be named "CalvingMIP_EXP1_Kori_ULB.nc".  A list of the required data fields is below. To aid analysis of results, please make sure that variable names are an exact match **A matlab script that correctly formats results into this format is available in the code section.** An example of correctly formatted results are available from the PROTECT data servers, access available upon request.

Naming conventions have been chosen to, as far as possible, be compatible with [the ISMIP6 naming conventions](https://www.climate-cryosphere.org/wiki/index.php?title=ISMIP6-Projections2300-Antarctica#A2.3.3_Table_A1:_Variable_request_for_ISMIP6) to allow for later comparison between projects.

Of particular note for CalvingMIP is the variable 'tendlicalvf', tendency of land ice mass due to calving. To avoid confusion, we define this variable to be the total, domain wide mass flux of ice at the calving front (Calving front ice velocity times calving front ice thickness times ice density) **irrespective of whether the calving front is advancing, retreating or stationary**.

| NetCDF Variable name    | NetCDF Standard name | Description | Units | 
| ----------- | ----------- |----------- |----------- |
| X  |   | X coordinates of results grid  | m      | 
| Y  |  | X coordinates of results grid  | m      | 
| Time1 |  | Simulation time of yearly line profiles and calving front results  |  a      | 
| Time100 |  | Simulation time of 100 yearly 2d snapshot results  |  a      |  
|  |  |    |  |
| xvelmean  |land_ice_vertical_mean_x_velocity  | X velocity  | m a<sup>-1</sup>      | 
| yvelmean  | land_ice_vertical_mean_y_velocity | Y velocity  | m a<sup>-1</sup>      | 
| lithk  |  land_ice_thickness | Ice thickness |  m      | 
| mask  | |Ice mask  |  grounded=1, floating=2, open ocean=3     | 
| topg |  bedrock_altimetry | Bedrock height|  m      | 
|  |  |    |  |
| iareafl |  grounded_ice_sheet_area| Total area of grounded ice|  m<sup>2</sup>        | 
| iareagr |  bedrock_altimetry | Total area of floating ice|  m<sup>2</sup>       | 
| lim |  land_ice_mass | Total mass of ice in the domain|  kg      | 
| limnsw |  land_ice_mass_not_displacing_sea_water | Total mass of ice in the domain that does not disoalce seawater (grounded)|  kg     | 
| tendlicalvf | tendency_of_land_ice_mass_due_to_calving | Total mass flux across the calving front|  kg  a<sup>-1</sup>     | 
| tendligroundf |  tendency_of_grounded_ice_mass | Total mass flux across the grounding line|  kg  a<sup>-1</sup>      | 
|  |  |    |  |
| iareatotalNW |  total_ice_area_NorthWest | Total area of grounded and floating ice in positive Y, negative X quadrant|  m<sup>2</sup>       | 
| iareatotalNE |  total_ice_area_NorthEast | Total area of grounded and floating ice in positive Y, positive X quadrant|  m<sup>2</sup>       | 
| iareatotalSW |  total_ice_area_SouthWest | Total area of grounded and floating ice in negative Y, negative X quadrant|  m<sup>2</sup>       | 
| iareatotalSE |  total_ice_area_SouthEast | Total area of grounded and floating ice in negative Y, positive X quadrant|  m<sup>2</sup>       | 
|  |  |    |  |
| lithkCapA  |land_ice_thickness_along_Caprona_A|  Caprona A ice thickness| m      | 
| sCapA |distance_along_profile_A | Distance from start of Caprona A | m      | 
| xvelmeanCapA | land_ice_vertical_mean_x_velocity_along_Caprona_A| Caprona A X velocity | m  a<sup>-1</sup>     | 
| yvelmeanCapA | land_ice_vertical_mean_y_velocity_along_Caprona_A| Caprona A Y velocity | m  a<sup>-1</sup>     |
| maskCapA  | |Ice mask along Caprona A  |  grounded=1, floating=2, open ocean=3     | 
| xcfCapA  | x_calving_front_on_Caprona_A |  Caprona A calving front X position| m      | 
| ycfCapA  | x_calving_front_on_Caprona_A |  Caprona A calving front Y position| m      | 
| xvelmeancfCapA  |land_ice_vertical_mean_x_velocity_at_calving_front_on_Caprona_A|  Caprona A Calving Front X velocity| m a<sup>-1</sup>       | 
| yvelmeancfCapA  |land_ice_vertical_mean_y_velocity_at_calving_front_on_Caprona_A|  Caprona A Calving Front Y velocity| m a<sup>-1</sup>        | 
| lithkcfCapA  |land_ice_thickness_at_calving_front_on_profile_A|  Caprona A Calving Front ice thickness| m      | 
|  |  |    |  |
| lithkCapB  |land_ice_thickness_along_Caprona_B|  Caprona B ice thickness| m      | 
| sCapB |distance_along_Caprona_B | Distance from start of Caprona B | m      | 
| xvelmeanCapB | land_ice_vertical_mean_x_velocity_along_Caprona_B| Caprona B X velocity | m  a<sup>-1</sup>     | 
| yvelmeanCapB | land_ice_vertical_mean_y_velocity_along_Caprona_B| Caprona B Y velocity | m  a<sup>-1</sup>     |
| maskCapB  | |Ice mask along Caprona B  |  grounded=1, floating=2, open ocean=3     | 
| xcfCapB  | x_calving_front_on_Caprona_B |  Caprona B calving front X position| m      | 
| ycfCapB  | x_calving_front_on_Caprona_B |  Caprona B calving front Y position| m      | 
| xvelmeancfCapB  |land_ice_vertical_mean_x_velocity_at_calving_front_on_Caprona_B|  Caprona B Calving Front X velocity| m a<sup>-1</sup>       | 
| yvelmeancfCapB  |land_ice_vertical_mean_y_velocity_at_calving_front_on_Caprona_B|  Caprona B Calving Front Y velocity| m a<sup>-1</sup>        | 
| lithkcfCapB  |land_ice_thickness_at_calving_front_on_Caprona_B|  Caprona B Calving Front ice thickness| m      | 
|  |  |    |  |
| lithkCapC  |land_ice_thickness_along_Caprona_C|  Caprona C ice thickness| m      | 
| sCapC |distance_along_Caprona_C | Distance from start of Caprona C | m      | 
| xvelmeanCapC | land_ice_vertical_mean_x_velocity_along_Caprona_C| Caprona C X velocity | m  a<sup>-1</sup>     | 
| yvelmeanCapC | land_ice_vertical_mean_y_velocity_along_Caprona_C| Caprona C Y velocity | m  a<sup>-1</sup>     |
| maskCapC  | |Ice mask along Caprona C  |  grounded=1, floating=2, open ocean=3     | 
| xcfCapC  | x_calving_front_on_Caprona_C |  Caprona C calving front X position| m      | 
| ycfCapC  | x_calving_front_on_Caprona_C |  Caprona C calving front Y position| m      | 
| xvelmeancfCapC  |land_ice_vertical_mean_x_velocity_at_calving_front_on_Caprona_C|  Caprona C Calving Front X velocity| m a<sup>-1</sup>       | 
| yvelmeancfCapC  |land_ice_vertical_mean_y_velocity_at_calving_front_on_Caprona_C|  Caprona C Calving Front Y velocity| m a<sup>-1</sup>        | 
| lithkcfCapC  |land_ice_thickness_at_calving_front_on_Caprona_C|  Caprona C Calving Front ice thickness| m      | 
|  |  |    |  |
| lithkCapD  |land_ice_thickness_along_Caprona_D|  Caprona D ice thickness| m      | 
| sCapD |distance_along_Caprona_D | Distance from start of Caprona D | m      | 
| xvelmeanCapD | land_ice_vertical_mean_x_velocity_along_Caprona_D| Caprona D X velocity | m  a<sup>-1</sup>     | 
| yvelmeanCapD | land_ice_vertical_mean_y_velocity_along_Caprona_D| Caprona D Y velocity | m  a<sup>-1</sup>     |
| maskCapD  | |Ice mask along Caprona D  |  grounded=1, floating=2, open ocean=3     | 
| xcfCapD  | x_calving_front_on_Caprona_D |  Caprona D calving front X position| m      | 
| ycfCapD  | x_calving_front_on_Caprona_D |  Caprona D calving front Y position| m      | 
| xvelmeancfCapD  |land_ice_vertical_mean_x_velocity_at_calving_front_on_Caprona_D|  Caprona D Calving Front X velocity| m a<sup>-1</sup>       | 
| yvelmeancfCapD  |land_ice_vertical_mean_y_velocity_at_calving_front_on_Caprona_D|  Caprona D Calving Front Y velocity| m a<sup>-1</sup>        | 
| lithkcfCapD  |land_ice_thickness_at_calving_front_on_Caprona_D|  Caprona D Calving Front ice thickness| m      | 
|  |  |    |  |
| lithkHalA  |land_ice_thickness_along_Halbrane_A|  Halbrane A ice thickness| m      | 
| sHalA |distance_along_profile_A | Distance from start of Halbrane A | m      | 
| xvelmeanHalA | land_ice_vertical_mean_x_velocity_along_Halbrane_A| Halbrane A X velocity | m  a<sup>-1</sup>     | 
| yvelmeanHalA | land_ice_vertical_mean_y_velocity_along_Halbrane_A| Halbrane A Y velocity | m  a<sup>-1</sup>     |
| maskHalA  | |Ice mask along Halbrane A  |  grounded=1, floating=2, open ocean=3     | 
| xcfHalA  | x_calving_front_on_Halbrane_A |  Halbrane A calving front X position| m      | 
| ycfHalA  | x_calving_front_on_Halbrane_A |  Halbrane A calving front Y position| m      | 
| xvelmeancfHalA   |land_ice_vertical_mean_x_velocity_at_calving_front_on_Halbrane_A|  Halbrane A Calving Front X velocity| m a<sup>-1</sup>       | 
| yvelmeancfHalA   |land_ice_vertical_mean_y_velocity_at_calving_front_on_Halbrane_A|  Halbrane A Calving Front Y velocity| m a<sup>-1</sup>        | 
| lithkcfHalA   |land_ice_thickness_at_calving_front_on_Halbrane_A|  Halbrane A Calving Front ice thickness| m      | 
|  |  |    |  |
| lithkHalB  |land_ice_thickness_along_Halbrane_B|  Halbrane B ice thickness| m      | 
| sHalB |distance_along_Halbrane_B | Distance from start of Halbrane B | m      | 
| xvelmeanHalB | land_ice_vertical_mean_x_velocity_along_Halbrane_B| Halbrane B X velocity | m  a<sup>-1</sup>     | 
| yvelmeanHalB | land_ice_vertical_mean_y_velocity_along_Halbrane_B| Halbrane B Y velocity | m  a<sup>-1</sup>     |
| maskHalB  | |Ice mask along Halbrane B  |  grounded=1, floating=2, open ocean=3     | 
| xcfHalB  | x_calving_front_on_Halbrane_B |  Halbrane B calving front X position| m      | 
| ycfHalB  | x_calving_front_on_Halbrane_B |  Halbrane B calving front Y position| m      | 
| xvelmeancfHalB   |land_ice_vertical_mean_x_velocity_at_calving_front_on_Halbrane_B|  Halbrane B Calving Front X velocity| m a<sup>-1</sup>       | 
| yvelmeancfHalB   |land_ice_vertical_mean_y_velocity_at_calving_front_on_Halbrane_B|  Halbrane B Calving Front Y velocity| m a<sup>-1</sup>        | 
| lithkcfHalB   |land_ice_thickness_at_calving_front_on_Halbrane_B|  Halbrane B Calving Front ice thickness| m      | 
|  |  |    |  |
| lithkHalC  |land_ice_thickness_along_Halbrane_C|  Halbrane C ice thickness| m      | 
| sHalC |distance_along_Halbrane_C | Distance from start of Halbrane C | m      | 
| xvelmeanHalC | land_ice_vertical_mean_x_velocity_along_Halbrane_C| Halbrane C X velocity | m  a<sup>-1</sup>     | 
| yvelmeanHalC | land_ice_vertical_mean_y_velocity_along_Halbrane_C| Halbrane C Y velocity | m  a<sup>-1</sup>     |
| maskHalC  | |Ice mask along Halbrane C  |  grounded=1, floating=2, open ocean=3     | 
| xcfHalC  | x_calving_front_on_Halbrane_C |  Halbrane C calving front X position| m      | 
| ycfHalC  | x_calving_front_on_Halbrane_C |  Halbrane C calving front Y position| m      | 
| xvelmeancfHalC   |land_ice_vertical_mean_x_velocity_at_calving_front_on_Halbrane_C|  Halbrane C Calving Front X velocity| m a<sup>-1</sup>       | 
| yvelmeancfHalC   |land_ice_vertical_mean_y_velocity_at_calving_front_on_Halbrane_C|  Halbrane C Calving Front Y velocity| m a<sup>-1</sup>        | 
| lithkcfHalC   |land_ice_thickness_at_calving_front_on_Halbrane_C|  Halbrane C Calving Front ice thickness| m      | 
|  |  |    |  |
| lithkHalD  |land_ice_thickness_along_Halbrane_D|  Halbrane D ice thickness| m      | 
| sHalD |distance_along_Halbrane_D | Distance from start of Halbrane D | m      | 
| xvelmeanHalD | land_ice_vertical_mean_x_velocity_along_Halbrane_D| Halbrane D X velocity | m  a<sup>-1</sup>     | 
| yvelmeanHalD | land_ice_vertical_mean_y_velocity_along_Halbrane_D| Halbrane D Y velocity | m  a<sup>-1</sup>     |
| maskHalD  | |Ice mask along Halbrane D  |  grounded=1, floating=2, open ocean=3     | 
| xcfHalD  | x_calving_front_on_Halbrane_D |  Halbrane D calving front X position| m      | 
| ycfHalD  | x_calving_front_on_Halbrane_D |  Halbrane D calving front Y position| m      | 
| xvelmeancfHalD   |land_ice_vertical_mean_x_velocity_at_calving_front_on_Halbrane_D|  Halbrane C Calving Front X velocity| m a<sup>-1</sup>       | 
| yvelmeancfHalD   |land_ice_vertical_mean_y_velocity_at_calving_front_on_Halbrane_D|  Halbrane C Calving Front Y velocity| m a<sup>-1</sup>        | 
| lithkcfHalD   |land_ice_thickness_at_calving_front_on_Halbrane_D|  Halbrane D Calving Front ice thickness| m      | 
|  |  |    |  |
# Example Results

Example results for this experiment using the Kori model are shown below.  
![Exp5](https://user-images.githubusercontent.com/101329941/217232771-e5592aac-f82f-4343-876e-dc4ef3d0d545.gif)

<figcaption align = "center"><b>Fig.1 - Experiment 5 - Ice thickness and velocities </b></figcaption>


