# Overview

**Experiment 3** is intended to provide initial conditions for future calving experiments using the [Thule domain](https://github.com/JRowanJordan/CalvingMIP/wiki/Thule-domain) as well as test participating models capability to maintain a steady unchanging calving front. To this end. we spin up an ice sheet in the Thule domain from no initial ice thickness to an ice sheet in steady state with a calving front located in a circul with radius 750 km from the centre of the domain. The calving front position should be maintained by imposing a calving rate that is equal and opposite to the ice velocity at the calving front, resulting in a calving front position that does not move. The Thule domain has at least two possible steady states depending on whether the simulation spins up from zero initial ice thickness or has a large initial ice thickness. In this case, the intended steady state is that which is achieved from zero initial ice thickness, with the ice ungrounded from the Benett underwater ridges located under the North and South Tsalal ice shelves

Note that, in this particular experiment, we are not interested in the exact means by which this steady state condition is achieved but instead are concerned with the final steady state. For example, when using the Kori ice model to perform this experiment we first ran the model to a steady state with no imposed calving front position, allowing the model to evolve across the entire model domain. We then directly imposed a calving front in the required position, allowing the model to achieve a new steady state in line with the calving front position. Finaly, we switched to maintaining the calving front position via means of an applied calving rate rather than "hard coding" it to be in a specific location.

# Required Results

A snapshot of ice thickness, velocities and mask on the common results grid should be provided for the final, steady state ice sheet. The common results grid is a regular, uniform grid of 800 km by 800 km with a resolution of 10 km centered on the middle of the domain (0,0). This gives dimensions of 161 by 161, with X and Y values ranging from -800 km to 800 km. We also ask that participants provide a profile of results approximately every 10 km along the eight experimental profiles of the Thule domain, namely;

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
| VX  | X velocity  | m a<sup>-1</sup>      | 161 by 161  |
| VY  | Y velocity  | m a<sup>-1</sup>      | 161 by 161  |
| H  | Ice thickness | m      | 161 by 161  |
| Mask  | Ice mask  |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161  |
|  |  |    |  |
| Caprona_A_H  |  Caprona A ice thickness| m      | 161 by 161  |
| Caprona_A_S  | Distance from start of Caprona profile A | m      | 161 by 161  |
| Caprona_A_VX | Caprona A X velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Caprona_A_VX | Caprona A Y velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Caprona_A_Mask | Caprona A ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 |
|  |  |    |  |
| Caprona_B_H  |  Caprona B ice thickness| m      | 161 by 161  |
| Caprona_B_S  | Distance from start of Caprona profile B | m      | 161 by 161  |
| Caprona_B_VX | Caprona B X velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Caprona_B_VX | Caprona B Y velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Caprona_B_Mask | Caprona B ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 |
|  |  |    |  |
| Caprona_C_H  |  Caprona C ice thickness| m      | 161 by 161  |
| Caprona_C_S  | Distance from start of Caprona profile C | m      | 161 by 161  |
| Caprona_C_VX | Caprona C X velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Caprona_C_VX | Caprona C Y velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Caprona_C_Mask | Caprona C ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 |
|  |  |    |  |
| Caprona_D_H  |  Caprona D ice thickness| m      | 161 by 161  |
| Caprona_D_S  | Distance from start of Caprona profile D | m      | 161 by 161  |
| Caprona_D_VX | Caprona D X velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Caprona_D_VX | Caprona D Y velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Caprona_D_Mask | Caprona D ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 |

|  |  |    |  |
| Halbrane_A_H  |  Halbrane A ice thickness| m      | 161 by 161  |
| Halbrane_A_S  | Distance from start of Halbrane profile A | m      | 161 by 161  |
| Halbrane_A_VX | Halbrane A X velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Halbrane_A_VX | Halbrane A Y velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Halbrane_A_Mask | Halbrane A ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 |
|  |  |    |  |
| Halbrane_B_H  |  Halbrane B ice thickness| m      | 161 by 161  |
| Halbrane_B_S  | Distance from start of Halbrane profile B | m      | 161 by 161  |
| Halbrane_B_VX | Halbrane B X velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Halbrane_B_VX | Halbrane B Y velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Halbrane_B_Mask | Halbrane B ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 |
|  |  |    |  |
| Halbrane_C_H  |  Halbrane C ice thickness| m      | 161 by 161  |
| Halbrane_C_S  | Distance from start of Halbrane profile C | m      | 161 by 161  |
| Halbrane_C_VX | Halbrane C X velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Halbrane_C_VX | Halbrane C Y velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Halbrane_C_Mask | Halbrane C ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 |
|  |  |    |  |
| Halbrane_D_H  |  Halbrane D ice thickness| m      | 161 by 161  |
| Halbrane_D_S  | Distance from start of Halbrane profile D | m      | 161 by 161  |
| Halbrane_D_VX | Halbrane D X velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Halbrane_D_VX | Halbrane D Y velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Halbrane_D_Mask | Halbrane D ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 |














# Example Results

Example results for this experiment using the Kori model are shown below.  
![Exp3Snapshot](https://user-images.githubusercontent.com/101329941/213682741-2ecdb6af-c5a4-493a-b363-cf952e0ff6ba.png)

<figcaption align = "center"><b>Fig.1 - Ice thickness and velocities from the steady state solution to Experiment 3 </b></figcaption>

![ThuleProfiles](https://user-images.githubusercontent.com/101329941/213682708-88bc3f40-9879-4322-bee2-85a7a1c4e7ea.png)

<figcaption align = "center"><b>Fig.2 - Ice thickness along the eight profiles from the steady state solution to Experiment 3 </b></figcaption>
