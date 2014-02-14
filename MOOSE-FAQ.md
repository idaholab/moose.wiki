## Supported Finite Element Types
The following is a list of finite element families and
their valid orders within the MOOSE framework.

Any families with a * next to their name haven't been used yet by
anyone using MOOSE (as far as the authors know). "ANY" means that
you can use any order from FIRST through FORTYTHIRD.

* `BERNSTEIN`*: ANY
* `LAGRANGE`: FIRST, SECOND, THIRD (THIRD only in 1D)
* `L2_LAGRANGE`*: FIRST, SECOND, THIRD (THIRD only in 1D)
* `CLOUGH`: SECOND, THIRD
* `HERMITE`: THIRD
* `HIERARCHIC`: ANY
* `L2_HIERARCHIC`*: ANY
* `MONOMIAL`: ANY
* `SCALAR`: ANY
* `SZABAB`*: FIRST through SEVENTH
* `XYZ`: ANY


## MooseTypes
## MooseEnum
## MooseSetup
## Coupling
## AuxKernels
## BoundaryConditions
## Functions
## UserObjects
## Preconditioning
## Restart
## Misc
## Warnings
## Petsc 3.1 to 3.3

