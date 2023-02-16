Results should be submitted as a NETcdf file, with naming convention of "CalvingMIP_Exp1_MODELNAME_INSTITUTION NAME.nc". Ice thickness and velocies that fall beyond the calving front (in the open ocean, ice mask=3) should be assigned values of NaN. A list of the required data fields is below. To aid analysis of results, please make sure that variable names are an exact match.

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

