**Model description**

Úa is a finite element ice flow model written in Matlab. It represents ice flow as a 2D system, solving for either the shallow-shelf (SSA) or shallow-ice (SIA) approximation. It has been applied to many problems across the cryosphere by a growing community of users, and has participated in several previous model intercomparison experiments. The model is under constant development to improve functionality and add new features, with the latest version always available to download at [https://github.com/GHilmarG/UaSource](https://github.com/GHilmarG/UaSource).



**Calving implementation**

The position of the evolving calving front is calculated using a level-set method. A calving rate - the difference between the retreat rate and the ice velocity normal to the calving front - can be calculated by whichever method the user chooses, and several existing calving laws are already available as options in the code. In areas where calving is calculated to occur, ice is removed using an additional melt rate term prescribed implicitly as a function of the ice thickness.