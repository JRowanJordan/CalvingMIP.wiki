CalvingMIP uses a modified version of the Thule artificial ice sheet domain proposed by Hilmar Gudmundsson (described [here](https://github.com/JRowanJordan/CalvingMIP/files/8878985/ThuleDescription-Version0k1.pdf)).

To better accommodate a wider range of participating models the overall domain has been shrunk in size whilst maintaining the same aspect ratio. A Matlab function for the bedrock bathymetry (B) for the domain used in CalvingMIP is given by;

    B=function (x , y )  
    % parameters  
    R=400e3 ;  
    Bc=450;  
    Bl=-1000;  
    Ba=550;  
    rc=0;  
    % polar coordinates  
    r=sqrt (x.*x+y.*y) ;  
    theta=atan2(y,x) ;  
    % B calculation  
    l=R-cos(2*theta ).*R/2 ;  
    a=Bc-(Bc-Bl )*( r=rc ).^2./(R-rc).^2 ;  
    B=Ba*cos(3*pi*r./l)+a ;  
    end  

We deliberately do not make any prescriptions in regard to model resolution and leave this decision ultimately up to individual participants. As the bathymetry is mathematically defined as a continuous function it should be useable for a variety of model frameworks.


![image](https://user-images.githubusercontent.com/101329941/173071752-839f4c9e-d7f2-4314-b7d6-b54fba3a04ea.png)
<figcaption align = "center"><b>Fig.2 -Thule bathymetry</b></figcaption>

![image](https://user-images.githubusercontent.com/101329941/173071798-de62d856-dd14-4759-8ea5-df84696f3f18.png)

<figcaption align = "center"><b>Fig.2 - Top down view of Thule bathymetry</b></figcaption>

