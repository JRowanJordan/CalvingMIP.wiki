# Overview

**Experiment 2** is intended to act as a validation test where models can demonstrate their ability to both retreat and advance a circular calving front a given rate in a controlled, spatially symetrical fashion. We use the steady state solution obtained from Experiment 1 in the circular domain as the initial condition for this experiment, with the initial calving front position located a distance of 750 km from the centre of the domain. For the first half of the experiment the calving front will be made to retreat, before advancing during the second half of the experiment and reaching a final position that is the same as its initial position by the end of the simulation.

To achieve a particular rate of position change in the calving front we impose a calving rate suche that the difference between this imposed calving rate and the ice velocity at the calving front is equal to the desired rate of change in calving front position. For this experiment we seek to simulate a calving front thats rate of change of position varies in a sinusoidal fashion for the 1000 years of the simulation. For the first 500 years the calving front position retreats before advancing in the second 500 years of the simulation. The retreat rate reaches a maximum of 300 m/a after 250 years, is zero at 500 years and then reachs a maximum advance rate of 300 m/a after 750 years. The rate of calving position change (Wv) at a given year (t) is given by;

Wv = -300*sin(2 $\times$ $\pi$ $\times$ t/1000)

with Wv positive for an advancing calving front, negative for a retreating. The calving rate (Cr) required to achieve this value of Wv can be deterimed from the ice velocity at the calving front (Iv) such that

Cr = Iv-Wv

with the calving rate definied as positive in the direction towards the ground line (Cr = +100 m/a would imply that 100 horizontal metres of ice are calved per year)

This experiment has been deliberately chosen to test a number of aspects of implementing a calving front within one experiment where the simulated results can be easily compared to the expected result. This experiment will test models capabilities to not only retreat a calving front but also alow it to advance again. The calving rate has also been deliberately chosen to vary in time and thus not be a neat multiple of model grid resolution. This will require participating models to consider a method for tracking the position of the calving front at the sub grid scale to accurately track its position over time. The rate of advance has also been chosen to be less than the ice velocity at the calving front, as having the calving front advancing quicker than the ice at the calving front would be unphysical. By specifying a perfect circle that contracts and expands in time as the calving front boundary we also test model symetry when utilising discrete grids or meshes.


# Required Results

A snapshot of ice thickness, velocities and mask on the common results grid should be provided every 100 years of simulation time, with the time=0 snapshot acting as the initial conditions (which should be the same as the final steady state solution from Experiment 1). The common results grid is a regular, uniform grid of 800 km by 800 km with a resolution of 10 km centered on the middle of the domain (0,0). This gives dimensions of 161 by 161, with X and Y values ranging from -800 km to 800 km. We also ask that participants provide a profile of results approximately every 10 km along the four experimental profiles going through the domain center located at (0,0) every year of simulation time.

* Along the line x=0 (Profile A)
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
| VX  | X velocity  | m a<sup>-1</sup>      | 161 by 161 by 11 |
| VY  | Y velocity  | m a<sup>-1</sup>      | 161 by 161 by 11 |
| H  | Ice thickness | m      | 161 by 161 by 11  |
| Mask  | Ice mask  |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 by 11|
|  |  |    |  |
| Profile_A_H  |  Profile A ice thickness| m      | 161 by 161 by 1001 |
| Profile_A_S  | Distance from start of profile A | m      | 161 by 161 by 1001  |
| Profile_A_VX | Profile A X velocity | m  a<sup>-1</sup>     | 161 by 161 by 1001  |
| Profile_A_VX | Profile A Y velocity | m  a<sup>-1</sup>     | 161 by 161 by 1001  |
| Profile_A_Mask | Profile A ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 by 1001  |
|  |  |    |  |
| Profile_B_H  |  Profile B ice thickness| m      | 161 by 161 by 1001   |
| Profile_B_S  | Distance from start of profile B | m      | 161 by 161 by 1001  |
| Profile_B_VX | Profile B X velocity | m  a<sup>-1</sup>     | 161 by 161 by 1001  |
| Profile_B_VX | Profile B Y velocity | m  a<sup>-1</sup>     | 161 by 161 by 1001  |
| Profile_B_Mask | Profile B ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 by 1001  |
|  |  |    |  |
| Profile_C_H  |  Profile C ice thickness| m      | 161 by 161 by 1001  |
| Profile_C_S  | Distance from start of profile C | m      | 161 by 161 by 1001  |
| Profile_C_VX | Profile C X velocity | m  a<sup>-1</sup>     | 161 by 161 by 1001  |
| Profile_C_VX | Profile C Y velocity | m  a<sup>-1</sup>     | 161 by 161 by 1001  |
| Profile_C_Mask | Profile C ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 by 1001  |
|  |  |    |  |
| Profile_D_H  |  Profile D ice thickness| m      | 161 by 161  by 1001  |
| Profile_D_S  | Distance from start of profile D | m      | 161 by 161 by 1001  |
| Profile_D_VX | Profile D X velocity | m  a<sup>-1</sup>     | 161 by 161 by 1001  |
| Profile_D_VX | Profile D Y velocity | m  a<sup>-1</sup>     | 161 by 161 by 1001  |
| Profile_D_Mask | Profile D ice Mask |  1 for grounded, 2 for floating, 3 for open ocean     | 161 by 161 by 1001 |


# Example Results

Example results for this experiment using the Kori model are shown below.  

![Exp2](https://user-images.githubusercontent.com/101329941/213685740-da39d54f-f2f2-497e-8599-99b80b45292d.gif)
<figcaption align = "center"><b>Fig.1 - Experiment 2 - Ice thickness and velocities </b></figcaption>

![Exp2Series](https://user-images.githubusercontent.com/101329941/213685966-0c9c0603-02a4-4aa0-a812-8352550c21fa.gif)
<figcaption align = "center"><b>Fig.2 - Experiment 2 - Ice thickness along the profile lines in the circular domain. </b></figcaption>

![Exp2SeriesZoom](https://user-images.githubusercontent.com/101329941/213686006-07541eb3-276a-405a-bc6c-8ef6e506c63c.gif)
<figcaption align = "center"><b>Fig.2 - Experiment 2 - Ice thickness along the half-profile lines in the circular domain. </b></figcaption>






