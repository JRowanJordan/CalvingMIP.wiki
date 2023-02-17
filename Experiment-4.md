# Overview

**Experiment 4** is intended to investigate the effect of an imposed rate of calving front retreat and advance with more complex, but still idealised, bedrock geometry. This experiment uses the steady state Thule Geometry optained from Experiment 4 for the initial conditions. The extent of calving front retreat is such that we would expect to see a corresponding change in grounding line position due to changes in ice shelf buttressing. Knowing if different models experience a difference in the rate or extent of grounding line retreat will be of importance for putting future CalvingMIP experiments in their proper context. This experiment is also intended to test the symetry of model results, with profiles of results over geometricaly idential abthymetry. We specifically do not allow grounding ice to calve in this domain, under no circumstances should grounded ice be calved. This will result in a more complex velocity field, with the choice of where exactly the velocity considered to be "at the calving front" is taken likely to have an impact on the exact pattern of calving front retreat. 

For the first 500 years of the simulation the imposed rate of calving position change varies in a sinusoidal fashion, similar to Experiment 2. The retreat rate reaches a maximum of 750 m/a after 250 years before reducing to zero at 500 years. The rate of calving position change (Wv) at a given year (t) is given by;

Wv = -750*sin(2 $\times$ $\pi$ $\times$ t/1000)

with Wv positive for an advancing calving front, negative for a retreating. The calving rate (Cr) required to achieve this value of Wv can be deterimed from the ice velocity at the calving front (Iv) such that

Cr = Iv-Wv

with the calving rate definied as positive in the direction towards the grounding line (Cr = +100 m/a would imply that 100 horizontal metres of ice are calved per year)

For the second half of the experiment the ice front is alowed to freely advance, with no calving imposed. This is intended to sidestep any potential issues that may occur if the ice velocity were to be less than the rate of calving position advance if it followed a sinusoidal rate of advance like Experiment 2. We also do not allow the calving front to advance past its initial position to prevent any issues arising from ice advancing past the model domain boundary.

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

| NetCDF Variable name    | Description | Units | Dimensions |
| ----------- | ----------- |----------- | ----------- |
| Time | Simulation time  |  a      | 1  |
| X  | X coordinates of results grid  | m      | 161  |
| Y  | X coordinates of results grid  | m      | 161  |
| VX  | X velocity  | m a<sup>-1</sup>      | 161 by 161 by 11 |
| VY  | Y velocity  | m a<sup>-1</sup>      | 161 by 161 by 11 |
| H  | Ice thickness | m      | 161 by 161 by 11 |
| Mask  | Ice mask  |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 by 11 |
|  |  |    |  |
| Caprona_A_H  |  Caprona A ice thickness| m      | 161 by 161 by 11 |
| Caprona_A_S  | Distance from start of Caprona profile A | m      | 161 by 161 by 11 |
| Caprona_A_VX | Caprona A X velocity | m  a<sup>-1</sup>     | 161 by 161 by 11 |
| Caprona_A_VX | Caprona A Y velocity | m  a<sup>-1</sup>     | 161 by 161 by 11 |
| Caprona_A_Mask | Caprona A ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 by 11 |
|  |  |    |  |
| Caprona_B_H  |  Caprona B ice thickness| m      | 161 by 161 by 11 |
| Caprona_B_S  | Distance from start of Caprona profile B | m      | 161 by 161 by 11  |
| Caprona_B_VX | Caprona B X velocity | m  a<sup>-1</sup>     | 161 by 161 by 11 |
| Caprona_B_VX | Caprona B Y velocity | m  a<sup>-1</sup>     | 161 by 161 by 11 |
| Caprona_B_Mask | Caprona B ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 by 11 |
|  |  |    |  |
| Caprona_C_H  |  Caprona C ice thickness| m      | 161 by 161 by 11 |
| Caprona_C_S  | Distance from start of Caprona profile C | m      | 161 by 161 by 11 |
| Caprona_C_VX | Caprona C X velocity | m  a<sup>-1</sup>     | 161 by 161 by 11 |
| Caprona_C_VX | Caprona C Y velocity | m  a<sup>-1</sup>     | 161 by 161 by 11 |
| Caprona_C_Mask | Caprona C ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 by 11 |
|  |  |    |  |
| Caprona_D_H  |  Caprona D ice thickness| m      | 161 by 161 by 11 |
| Caprona_D_S  | Distance from start of Caprona profile D | m      | 161 by 161 by 11 |
| Caprona_D_VX | Caprona D X velocity | m  a<sup>-1</sup>     | 161 by 161 by 11  |
| Caprona_D_VX | Caprona D Y velocity | m  a<sup>-1</sup>     | 161 by 161 by 11 |
| Caprona_D_Mask | Caprona D ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 by 11 |

|  |  |    |  |
| Halbrane_A_H  |  Halbrane A ice thickness| m      | 161 by 161 by 11  |
| Halbrane_A_S  | Distance from start of Halbrane profile A | m      | 161 by 161 by 11  |
| Halbrane_A_VX | Halbrane A X velocity | m  a<sup>-1</sup>     | 161 by 161 by 11 |
| Halbrane_A_VX | Halbrane A Y velocity | m  a<sup>-1</sup>     | 161 by 161 by 11 |
| Halbrane_A_Mask | Halbrane A ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 by 11 |
|  |  |    |  |
| Halbrane_B_H  |  Halbrane B ice thickness| m      | 161 by 161 by 11 |
| Halbrane_B_S  | Distance from start of Halbrane profile B | m      | 161 by 161 by 11  |
| Halbrane_B_VX | Halbrane B X velocity | m  a<sup>-1</sup>     | 161 by 161 by 11 |
| Halbrane_B_VX | Halbrane B Y velocity | m  a<sup>-1</sup>     | 161 by 161 by 11 |
| Halbrane_B_Mask | Halbrane B ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 by 11 |
|  |  |    |  |
| Halbrane_C_H  |  Halbrane C ice thickness| m      | 161 by 161 by 11 |
| Halbrane_C_S  | Distance from start of Halbrane profile C | m      | 161 by 161 by 11  |
| Halbrane_C_VX | Halbrane C X velocity | m  a<sup>-1</sup>     | 161 by 161 by 11 |
| Halbrane_C_VX | Halbrane C Y velocity | m  a<sup>-1</sup>     | 161 by 161 by 11 |
| Halbrane_C_Mask | Halbrane C ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 by 11 |
|  |  |    |  |
| Halbrane_D_H  |  Halbrane D ice thickness| m      | 161 by 161 by 11 |
| Halbrane_D_S  | Distance from start of Halbrane profile D | m      | 161 by 161 by 11  |
| Halbrane_D_VX | Halbrane D X velocity | m  a<sup>-1</sup>     | 161 by 161 by 11 |
| Halbrane_D_VX | Halbrane D Y velocity | m  a<sup>-1</sup>     | 161 by 161 by 11 |
| Halbrane_D_Mask | Halbrane D ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 by 11 |

# Example Results

Example results for this experiment using the Kori model are shown below.  
![Exp4](https://user-images.githubusercontent.com/101329941/213683587-53d23a6b-9f7d-4068-a0a9-aeaa753eaf2c.gif)

<figcaption align = "center"><b>Fig.1 - Experiment 4 - Ice thickness and velocities </b></figcaption>

![Exp4Series](https://user-images.githubusercontent.com/101329941/213683784-7383b525-4122-42e8-a2dc-8b077658ab53.gif)

<figcaption align = "center"><b>Fig.2 - Experiment 4 - Ice thickness along the eight experimental profiles </b></figcaption>
