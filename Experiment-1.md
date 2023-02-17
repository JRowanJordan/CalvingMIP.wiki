# Overview 

**Experiment 1** is intended to provide initial conditions for future calving experiments using the [circular domain](https://github.com/JRowanJordan/CalvingMIP/wiki/Circular-domain) as well as test participating models capability to maintain a steady unchanging calving front. To this end. we spin up an ice sheet in the circular domain from no initial ice thickness to an ice sheet in steady state with a calving front located in a circular with radius 750 km from the centre of the domain. The calving front position should be maintained by imposing a calving rate that is equal and opposite to the ice velocity at the calving front, resulting in a calving front position that does not move.

Note that, in this particular experiment, we are not interested in the exact means by which this steady state condition is achieved but instead are concerned with the final steady state. For example, when using the Kori ice model to perform this experiment we first ran the model to a steady state with no imposed calving front position, allowing the model to evolve across the entire model domain. We then directly imposed a calving front in the required position, allowing the model to achieve a new steady state in line with the calving front position. Finaly, we switched to maintaining the calving front position via means of an applied calving rate rather than "hard coding" it to be in a specific location.

# Required Results

A snapshot of ice thickness, velocities and mask on the common results grid should be provided for the final, steady state ice sheet. The common results grid is a regular, uniform grid of 800 km by 800 km with a resolution of 10 km centered on the middle of the domain (0,0). This gives dimensions of 161 by 161, with X and Y values ranging from -800 km to 800 km. We also ask that participants provide a profile of results approximately every 10 km along the four experimental profiles going through the domain center located at (0,0).

* Along the line x=0 (Profile A)
[Circle_Profiles.csv](https://github.com/JRowanJordan/CalvingMIP/files/10765670/Circle_Profiles.csv)

* Along the line y=-x (Profile B)
* Along the line y=0 (Profile C)
* Along the line y=x (Profile D)

If possible, we request that participants use this list of profile point coordinates [Circle_Profiles.csv](https://github.com/JRowanJordan/CalvingMIP/files/10765670/Circle_Profiles.csv).

Ice thickness should be given in units of meters, whilst velocity should be seperated into an X and Y component alligend with the results grid in units of m/a. All results should be interpolated onto the results grid in a linear fashion. Ice mask should be equal to 1 for grounded ice, 2 for floating ice, and 3 for open ocean with no ice. Results should be interpolated onto the results grid using a nearest neighbour method, such that its values are whole integers. Values of ice velocity and thickness that are in the open ocean should be set to NaN values, regardless of whether individual models utilising some manner of minimum ice thickness to represent open ocean or similar.

Results should be submitted as a NETcdf file, with naming convention of "CalvingMIP_EXPNUMBER_MODELNAME_INSTITUTION NAME.nc". For example, the results for Experiment 1 made using the Kori model by the group from Université libre de Bruxelles would be named "CalvingMIP_EXP1_Kori_ULB.nc".  A list of the required data fields is below. To aid analysis of results, please make sure that variable names are an exact match **A matlab script that correctly formats results into this format is available in the code section.** An example of correctly formatted results are available from the PROTECT data servers, access available upon request.

| NetCDF Variable name    | Description | Units | Dimensions |
| ----------- | ----------- |----------- | ----------- |
| Time | Simulation time  |  a      | 1  |
| X  | X coordinates of results grid  | m      | 161  |
| Y  | X coordinates of results grid  | m      | 161  |
| VX  | X velocity  | m a<sup>-1</sup>      | 161 by 161  |
| VY  | Y velocity  | m a<sup>-1</sup>      | 161 by 161  |
| H  | Ice thickness | m      | 161 by 161 by 1  |
| Mask  | Ice mask  |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161  |
|  |  |    |  |
| Profile_A_H  |  Profile A ice thickness| m      | 161 by 161  |
| Profile_A_S  | Distance from start of profile A | m      | 161 by 161  |
| Profile_A_VX | Profile A X velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Profile_A_VX | Profile A Y velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Profile_A_Mask | Profile A ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 |
|  |  |    |  |
| Profile_B_H  |  Profile B ice thickness| m      | 161 by 161  |
| Profile_B_S  | Distance from start of profile B | m      | 161 by 161  |
| Profile_B_VX | Profile B X velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Profile_B_VX | Profile B Y velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Profile_B_Mask | Profile B ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 |
|  |  |    |  |
| Profile_C_H  |  Profile C ice thickness| m      | 161 by 161  |
| Profile_C_S  | Distance from start of profile C | m      | 161 by 161  |
| Profile_C_VX | Profile C X velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Profile_C_VX | Profile C Y velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Profile_C_Mask | Profile C ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 |
|  |  |    |  |
| Profile_D_H  |  Profile D ice thickness| m      | 161 by 161  |
| Profile_D_S  | Distance from start of profile D | m      | 161 by 161  |
| Profile_D_VX | Profile D X velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Profile_D_VX | Profile D Y velocity | m  a<sup>-1</sup>     | 161 by 161  |
| Profile_D_Mask | Profile D ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 |

# Example Results 

Example results for this experiment using the Kori model are shown below.  

![Exp1-IceThickness](https://user-images.githubusercontent.com/101329941/213685507-b85fa7ce-a003-4f8f-9753-bc7b09210456.png)
<figcaption align = "center"><b>Fig.1 - Steady state solution to Experiment 1. Imposed calving front position is shown in red, grounding line in white and velocity vectors in black </b></figcaption>

![Exp1-Profiles](https://user-images.githubusercontent.com/101329941/213685416-6cc4f62d-1a5a-4a01-a540-0881e53e79a6.png)
<figcaption align = "center"><b>Fig.2 - Ice thickness along the four profiles from the steady state solution to Experiment 1 </b></figcaption>

![Exp1-Profiles_Zoom](https://user-images.githubusercontent.com/101329941/213684878-e04376af-b88c-49e4-b5ea-f39e7d347e8e.png)
<figcaption align = "center"><b>Fig.3 - Ice thickness along half of thefour profiles from the steady state solution to Experiment 1 </b></figcaption>



