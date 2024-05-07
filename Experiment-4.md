# Overview

**Experiment 4** is intended to investigate the effect of an imposed rate of calving front retreat and advance with more complex, but still idealised, bedrock geometry. This experiment uses the steady state Thule Geometry optained from Experiment 4 for the initial conditions. The extent of calving front retreat is such that we would expect to see a corresponding change in grounding line position due to changes in ice shelf buttressing. Knowing if different models experience a difference in the rate or extent of grounding line retreat will be of importance for putting future CalvingMIP experiments in their proper context. This experiment is also intended to test the symetry of model results, with profiles of results over geometricaly idential abthymetry. We specifically do not allow grounding ice to calve in this domain, under no circumstances should grounded ice be calved. This will result in a more complex velocity field, with the choice of where exactly the velocity considered to be "at the calving front" is taken likely to have an impact on the exact pattern of calving front retreat. 

For the first 500 years of the simulation the imposed rate of calving position change varies in a sinusoidal fashion, similar to Experiment 2. The retreat rate reaches a maximum of 750 m/a after 250 years before reducing to zero at 500 years. The rate of calving position change (Wv) at a given year (t) is given by;

Wv = -750*sin(2 $\times$ $\pi$ $\times$ t/1000)

with Wv positive for an advancing calving front, negative for a retreating. The calving rate (Cr) required to achieve this value of Wv can be deterimed from the ice velocity at the calving front (Iv) such that

Cr = Iv-Wv

with the calving rate definied as positive in the direction towards the grounding line (Cr = +100 m/a would imply that 100 horizontal metres of ice are calved per year)

For the second half of the experiment the ice front is alowed to freely advance, with no calving imposed. This is intended to sidestep any potential issues that may occur if the ice velocity were to be less than the rate of calving position advance if it followed a sinusoidal rate of advance like Experiment 2. We also do not allow the calving front to advance past its initial position to prevent any issues arising from ice advancing past the model domain boundary.

# Required Results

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
![Exp4](https://user-images.githubusercontent.com/101329941/213683587-53d23a6b-9f7d-4068-a0a9-aeaa753eaf2c.gif)

<figcaption align = "center"><b>Fig.1 - Experiment 4 - Ice thickness and velocities </b></figcaption>

![Exp4Series](https://user-images.githubusercontent.com/101329941/213683784-7383b525-4122-42e8-a2dc-8b077658ab53.gif)

<figcaption align = "center"><b>Fig.2 - Experiment 4 - Ice thickness along the eight experimental profiles </b></figcaption>
