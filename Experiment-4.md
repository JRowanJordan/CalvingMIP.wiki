**Experiment 4** is intended to investigate the response of ice shelf calving with complex underlying bedrock bathymetry. An imposed retreat in the calving front position will lead to a retreat in the grounding line position across the domain, before an advance in the calving front position reverses this trend.

This experiment uses the Thule domain described [here](https://github.com/JRowanJordan/CalvingMIP/wiki/Thule-domain), with an initial state the same as the final steady state obtained from Experiment 3. For the first 500 years of the simulation the imposed rate of calving position change varies in a sinusoidal fashion, similar to experiment 2. The retreat rate reaches a maximum of 750 m/a after 250 years before reducing to zero at 500 years. The rate of calving position change (Wv) at a given year (t) is given by;

Wv = -750*sin(2 $\times$ $\pi$ $\times$ t/1000)

with Wv positive for an advancing calving front, negative for a retreating.

For the second half of the experiment the ice front is alowed to freely advance, with no calving imposed. This is intended to sidestep any potential issues that may occur if the ice velocity were to be less than the rate of calving position advance if it followed a sinusoidal rate of advance like Experiment 2.

Example results for this experiment using the f.ETISh model are shown below.  

![AlgLSF-2-C750-1000_AdobeExpress](https://user-images.githubusercontent.com/101329941/203823228-9a6a728c-f71a-44bc-82d5-856d0086e8c8.gif)

<figcaption align = "center"><b>Fig.1 - Experiment 4 </b></figcaption>

