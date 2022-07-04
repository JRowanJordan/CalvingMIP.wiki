****Model overview****

f.ETISh (fast Elementary Thermomechanical Ice Sheet model) is an ice sheet model applicable to major ice sheets on Earth (both land-terminating and marine ice sheets) as well as on other planets (such as the Martian North Pole Layered Deposits). It reduces the three dimensional nature of ice sheet flow and its dynamics to a two-dimensional problem, while keeping the essential (or elementary) characteristics of ice sheet and ice stream flow (further model description available in the f.ETISh manual, available [here](https://github.com/JRowanJordan/CalvingMIP/files/9039986/FetishManual.pdf). Processes controlling grounding line motion are adapted in such a way that they can be represented at coarser resolutions. The model incorporates several methods of representing submarine melting, with calving implementation being actively developped.

**Calving Algorithm**

Calving in f.ETISh is implemented using a level set function (LSF) to define the calving front. The LSF at the calving front is defined to be 0, with ice covered cells having a positive value and ice-free cells a negative value. At each time step the position of the calving front evolves such that the calving front velocity (W) is equal to the ice velocity at the calving front (V) plus the calving rate (Cr). To simulate calving, an arbitrarily large melt rate is then applied to all grid cells where the LSF<0, such that all ice thickness is removed within a single time step. A simplified flowline model of this process is shown below.


![Calving2](https://user-images.githubusercontent.com/101329941/172872003-045a78b3-171b-4d6b-be68-bc5491a00c14.gif)
<figcaption align = "center"><b>Fig.1 - Flowline model of LSF Calving. Modelled ice thickness (blue), bedrock (red), LSF (green) amd calving front (red circle) for an ice shelf experiencing imposed front migration. </b></figcaption>

**Model capability checks**

Tests of the LSF method implementation within f.ETISh are shown below for an unmoving, advancing and retreating calving front. In each case the red line shows the expected position of the calving front, the blue line shows ice thickness whilst the black line shows bedrock bathymetry.

![Steady_AdobeExpress](https://user-images.githubusercontent.com/101329941/172875147-be02ac16-d641-4a2f-a330-65742e95ea9c.gif)
<figcaption align = "center"><b>Fig.2 - Maintaining a steady calving front. Ice thickness (blue) and intended calving front position (red). </b></figcaption>


![Advance_AdobeExpress (1)](https://user-images.githubusercontent.com/101329941/172875178-62b558e4-f681-441d-b7df-be5776ecea83.gif)
<figcaption align = "center"><b>Fig.3 - Advancing calving front. Ice thickness (blue) and intended calving front position (red). </b></figcaption>

In this particular case, the calving front position is alowed to advance at a faster rate then the natural speed of modelled ice front velocity, allowing a freely advancing ice front.

![Retreat_AdobeExpress](https://user-images.githubusercontent.com/101329941/172875189-39b26888-96e4-4e13-a0d3-f6a52b411605.gif)
<figcaption align = "center"><b>Fig.4 - Retreating calving front. Ice thickness (blue) and intended calving front position (red). </b></figcaption>

The LSF is an inherently unstable function and so needs to be reset periodically to prevent model blow up. During this rest the calving front position is rounded to the nearest grid boundary, which can result in a loss of information on calving front position. The test below shows the effect of a refresh rate deliberately chosen so that the imposed retreat rate is always mid-way between grid boundaries, resulting in a faster than expected calving rate.

![Retreat_10_AdobeExpress](https://user-images.githubusercontent.com/101329941/172876585-2953f871-1085-4a0b-87bb-cde5ccdc93e2.gif)
<figcaption align = "center"><b>Fig.5 - retreating calving front, (poorly chosen reset rate). Ice thickness (blue) and intended calving front position (red). </b></figcaption>

Note that the required "reset" time is heavily dependent on model domain and set up. In our idealised flow band set up a reset time of 100 timesteps (with dt=1 year) was found to be stable, in a MISMIP plus style domain ~15 timesteps (dt=1 year) was found to be stable whilst in the Thule domain a reset time of 50 timesteps (dt=0.5 years) has proved to be stable.
