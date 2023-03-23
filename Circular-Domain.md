# Overview

CalvingMIP Experiment 1 uses a simple, circular domain intended to promote a circular ice sheet surrounded by a floating, circular ice shelf. The area of this domain is chosen to be of a similar aspect to the Thule domain used for the rest of the Calving MIP experiments. 

A Matlab function for the bedrock bathymetry (B) for the circular domain is given by;

    R=800e3;
    Bc=900; 
    Bl=-2000; 
    Ba=1100;  

    function [B]=BedGeom(x,y,R,Bc,Bl)
    rc=0;
    r=sqrt(x.*x+y.*y);
    theta=atan2(y,x);
    B=Bc-(Bc-Bl)*(r-rc).^2./(R-rc).^2;
    end

This leads to a total domain size of approximately 1600 km by 1600 km. We deliberately do not make any prescriptions in regard to model resolution used throughot experiments, beyond the fact that results should converge with model resolution, and leave this decision ultimately up to individual participants. As the bathymetry is mathematically defined as a continuous function it should be useable for a variety of model frameworks.

# Reference grid

To aid in the comparison process all model results should be interpolated onto a common results grid, regardles of the actual grid/mesh resolution used to perform the experiments. The results grid is a regular grid of resolution 5km in both the x and y direction, with a point located at the domain center of (0,0) and x and y boundaries of -800 km to 800 km, leading to the grid dimensions being 161 by 161 data points.

# Experiment profiles

We request results along eight line profiles (refered to as Profile A-H) as part of the experimental results. These profiles are defined as lines that all begin in the centre of the domain located at (0,0) and are;

* Profile A (along the line x=0 in the positive y direction) 
* Profile B (along the line y=x in the positive x and y direction)
* Profile C (along the line y=0 in the positive x direction)
* Profile D (along the line y=-x in the positive x and negative y direction)
* Profile E (along the line x=0 in the negative y direction) 
* Profile F (along the line y=x in the negative x and y direction)
* Profile G (along the line y=0 in the negative x direction)
* Profile H (along the line y=-x in the negative x and positive y direction)

We request results ralong these profiles that are of the same order as the native model grid resolution, though some amount of interpolation is expected. Whilst we leave the exact position of the points up to individual participants, we do require that points distance along the profile is provided. 

Points used by the Kori model results are provided if participants would like to use them.
[Circle_Profiles.csv](https://github.com/JRowanJordan/CalvingMIP/files/11049793/Circle_Profiles.csv)

![ConeSurf](https://user-images.githubusercontent.com/101329941/203571735-f7fcd3bc-10ee-4ce6-b9ce-9c8f1dc1f351.png)
<figcaption align = "center"><b>Fig.1 -Circular domain bathymetry  </b></figcaption>

![Circular_Domain](https://user-images.githubusercontent.com/101329941/227173240-bf071a52-54c9-4cd4-bd20-e38aabdcbd91.png)
<figcaption align = "center"><b>Fig.2 -Circular domain experimental profiles as well as initial imposed calving front position.  </b></figcaption>