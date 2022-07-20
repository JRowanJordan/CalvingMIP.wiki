CalvingMIP uses a modified version of the Thule artificial ice sheet domain proposed by Hilmar Gudmundsson (described [here](https://github.com/JRowanJordan/CalvingMIP/files/8878985/ThuleDescription-Version0k1.pdf)).

To better accommodate a wider range of participating models the overall domain has been shrunk in size whilst maintaining the same aspect ratio. A Matlab function for the bedrock bathymetry (B) for the Thule domain is given by;

    R=800e3;
    Bc=900; 
    Bl=-2000; 
    Ba=1100;  

    function [B]=BedGeom(x,y,R,Bc,Bl,Ba)
    rc=0;
    r=sqrt(x.*x+y.*y);
    theta=atan2(y,x);
    l=R-cos(2*theta).*R/2;
    a=Bc-(Bc-Bl)*(r-rc).^2./(R-rc).^2;
    B=Ba*cos(3*pi*r./l)+a ;
    end

This leads to a total domain size of 2000 km by 2000 km. We are currently seeking to finalize the domain to be used in Calving MIP, and have been investigating a domain shrunk in all directions by a factor of 2 (R=400e3; Bc=450; Bl=-1000; Ba=550;) to see if it produces similar results in with a more manageable total domain size. Any feedback about the proposed domain would be greatly apprecciated (send all comments to james.rowan.jordan@ulb.be).


We deliberately do not make any prescriptions in regard to model resolution and leave this decision ultimately up to individual participants. As the bathymetry is mathematically defined as a continuous function it should be useable for a variety of model frameworks.

![ThuleSurf](https://user-images.githubusercontent.com/101329941/179952634-ec62fb08-f11c-40d0-9598-0a0b51322697.png)

<figcaption align = "center"><b>Fig.1 -Thule bathymetry  </b></figcaption>

![ThuleTop](https://user-images.githubusercontent.com/101329941/179952726-19afd522-493e-466c-b4d5-cba51efb7f59.png)

<figcaption align = "center"><b>Fig.2 - Top down view of Thule bathymetry </b></figcaption>

