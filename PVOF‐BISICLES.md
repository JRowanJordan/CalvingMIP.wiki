# Model Description

# Calving Implementation

BISICLES employs a pseudo volume-of-fluid method to capture the location of the calving front. 
An ice area fraction field $f(x,y,t)$ evolves over time according to the advection
equation: 

$\frac{\partial f}{\partial t} + {\bf{\nabla}_{xy}} \cdot \left ( \left [ \vec{u}-\vec{u}_c \right ] f \right ) = 0 $

# Capability Checks

