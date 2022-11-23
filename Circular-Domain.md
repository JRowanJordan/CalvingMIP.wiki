CalvingMIP Experiment 1 uses a simple, circular domain intended to promote a circular ice sheet surrounded by a floating, circular ice shelf. The area of this domain is chosen to be of a similar aspect to the Thule domain used for the rest of the Calving MIP experiments. 

A Matlab function for the bedrock bathymetry (B) for the Thule domain is given by;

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

This leads to a total domain size of approximately 1600 km by 1600 km. We deliberately do not make any prescriptions in regard to model resolution, beyond the fact that results should converge with model resolution, and leave this decision ultimately up to individual participants. As the bathymetry is mathematically defined as a continuous function it should be useable for a variety of model frameworks.

![ThuleSurf](https://user-images.githubusercontent.com/101329941/179952634-ec62fb08-f11c-40d0-9598-0a0b51322697.png)

<figcaption align = "center"><b>Fig.1 -Thule bathymetry  </b></figcaption>

![ThuleTop](https://user-images.githubusercontent.com/101329941/179952726-19afd522-493e-466c-b4d5-cba51efb7f59.png)
