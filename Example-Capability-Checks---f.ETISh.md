Calving in f.ETISh is implemented using a level set function (LSF) to define the calving front. The LSF at the calving front is defined to be 0, with ice covered cells having a positive value and ice free cells a negative value. At each time step the position of the calving front evolves such that the calving front velocity (W) is equal to the ice velocity at the calving front (V) plus the claving rate (Cr). To simulate calving an arbitarly large melt rate is then applied to all grid cells where the LSF<0, such that all ice thickness is removed within a single time step. A simplified flowline model of this process is shown below.


![Calving2_AdobeExpress](https://user-images.githubusercontent.com/101329941/172868214-5abeb985-9acb-4ff1-95ca-6bf5c2c7180d.gif)

