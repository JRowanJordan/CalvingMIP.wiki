**Model description**

Úa is a finite element ice flow model written in Matlab. It represents ice flow as a 2D system, solving for either the shallow-shelf (SSA) or shallow-ice (SIA) approximation. The model is under constant development, with the latest version always available to download at [https://github.com/GHilmarG/UaSource](https://github.com/GHilmarG/UaSource).



**Calving implementation**

The position of the evolving calving front is calculated using a level-set method. A calving rate - the difference between the retreat rate and the ice velocity normal to the calving front - can be calculated by whichever method the user chooses, and several existing calving laws are already available as options in the code. In areas where calving is calculated to occur, ice is removed using an additional melt rate term prescribed implicitly as a function of the ice thickness.