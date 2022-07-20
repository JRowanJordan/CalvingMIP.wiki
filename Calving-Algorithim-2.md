Calving Algorithim 2 is desinged to test participating models capabilities to retrat a calving front at a fixed rate in time until all floating ice in the domain has been removed. The end result of this experiemnt will serve as the basis for Calving Algorithim 3. The experiemnt takes the following steps;

- Initial conditions are provided from Calving Algorithim 1, namely a steady state calving front that is a circle with radius R=375 km from the middle of the domain.
- A constnat forcing is applied to the calving front such that it retreats by 1km/a. Note that this reteat is applied in a direction that directly opposes the ice velocity at the calving front rather than shrinking the circle defined by the initial calving front.
- Maintain this constant rate of retreat until there is no floating ice in the domain.

Example result using the f.ETISh model are shown below. Note that Calving in f.ETISh currently sometimes experiences problems when trying to calve a one grid cell wide ice shelf from both sides at the same time.  

!<img src="https://user-images.githubusercontent.com/101329941/173840200-367ddedf-f8ed-4b20-b798-2ec2f52944b9.gif" width="400" height="490">
![BAlg-2_AdobeExpress](https://user-images.githubusercontent.com/101329941/179941299-4d6f1d4f-3ed0-418e-a15b-c4f8612879aa.gif)
>
<figcaption align = "left"><b>Fig.2 - Calving Algorithim 2.  </b></figcaption
![BAlg-2_AdobeExpress](https://user-images.githubusercontent.com/101329941/179941299-4d6f1d4f-3ed0-418e-a15b-c4f8612879aa.gif)
>