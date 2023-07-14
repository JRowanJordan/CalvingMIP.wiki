# Model Description

# Calving Implementation

BISICLES employs a pseudo volume-of-fluid method to capture the location of the calving front. 
An ice area fraction field $f(x,y,t)$ evolves over time according to the advection
equation: 

$\frac{\partial f}{\partial t} +  \left [ \vec{u}-\vec{u}_c \right ] \cdot {\bf{\nabla}_{xy}} f = 0 $

# Capability Checks

