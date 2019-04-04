**Cactus (GRHydro) Outline:**

Solving equation (I) dUdt + dFdx = S:

U - Solution Vector

F - Flux Vector

S - Source Terms

Define primitive variables (ex. density and pressure)

(Numbered items correspond to specific program elements)

**1- Calculate stress energy tensor (T_munu)**

**2- Primitive to conservative (density, pressure, spatial metric --> D, S, Tau)**

**3- Reconstruction** (already in Pyro)

_-Changes from cell averaged conservative variables to boundary values_

**4- HLLE Riemann Solver** (already in Pyro, will need to edit characteristic wave speeds)

_-Solves Riemann problem at boundary to produce Flux vector, F_

**5- Calculate source terms S(T_munu,g,alpha)**

_T_munu - stress energy tensor_

_g - spacetime metric_

_alpha - lapse function_

**6- Update solution vector U using Equation (I)**

_-U_n --> U_n+1_

**7- Conservative to primitive**

This completes 1 time step, return to step **1**