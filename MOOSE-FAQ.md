[TOC]

* [Supported Finite Element Types](#supported_finite_element_types)
* [String-Derived Types](#string_derived_types)
* [MooseEnum](#moose_enum)
* [Moose Setup](#moose_setup)
* Coupling
* AuxKernels
* BoundaryConditions
* Functions
* UserObjects
* Preconditioning
* Restart
* Misc
* Warnings
* Petsc 3.1 to 3.3



<a name="supported_finite_element_types"></a>
### Supported Finite Element Types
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


<a name="string_derived_types"></a>
### String-Derived Types
MOOSE has a number of string-derived types that are provided to
improve type safety when writing Custom Actions, and for use within
the Peacock GUI.  When writing Custom Actions, you will encounter
compile-time (rather than run-time) errors about missing Parameters if
you fail to provide parameters of the correct types.

Some of the more common types are:

* `NonlinearVariableName`: This is the type that represents one of the
nonlinear variable names in your system.  Usually these are defined in
the `[Variables]` block.  An example of using this type with a params
object is given below:
```C++
params.set<NonlinearVariableName>("variable") = "density";
```

* `AuxVariableName`: This is the type that represents one of the
auxiliary variable names in your system. Usually these are defined in
the `[AuxVariables]` block.

* `VariableName`: This is a type for a generic variable name. This
applies mainly to `ElementPostprocessors`, `SidesetPostprocessors`,
and `NodalPostprocessors` when a variable name is expected.


<a name="moose_enum"></a>
### MooseEnum
`MooseEnum` is a class designed to be a "smart" replacement for the
C++ `enum` type. `MooseEnums` are intended for use anywhere in a input
file where your parameter has some fixed number of options. By using a
`MooseEnum` in your MOOSE object, your options will be propertly read
from the input file and checked against a master list of valid
options. In addition, pick-lists will be automatically displayed when
using Peacock. Note: MooseEnum is case-preserving, but not
case-sensitive.

An example of declaring and immediately using a `MooseEnum` in a
`validParams()` function is given below:
```C++
#include "MooseEnum.h"

template<>
InputParameters validParams<MyObject>()
{
  // Create a list of options (comma separated list of options
  // in a single string), and optionally supply a default option
  // as the second argument in the constructor
  MooseEnum myOptions("Option1, Option2, Option3, ...OptionN", "Option1");

  InputParameters params = validParams<ParentObject>();
  params.addParam<MooseEnum>("myProperty",  myOptions, "A property used in my calculation");

  return params;
}
```

You can extract a MooseEnum parameter like any other type, and it can
be reassigned.  The assignment will throw an error if the assigned
string is not valid for the MooseEnum (as defined in its constructor).
```C++
MooseEnum foo = getParam<MooseEnum>("myProperty");
foo = "Option2";
```

The MooseEnum can be compared to string literals:
```C++
if (foo == "Option1")
{
  // Do something with "Option1"
}
```

Or used in a switch statement (by default, the enumeration numbering starts at 1):
```C++
MooseEnum test("first, second, third", "first");

switch (test)
{
case 1:
  // do something with "first"
  break;

case 2:
  // do something with "second"
  break;

case 3:
  // do something with "third"
  break;

default:
  mooseError("Unhandled enumeration!");
}
```

<a name="moose_setup"></a>
### Moose Setup
Building MOOSE

Four things are needed before building MOOSE:

GNU compilers either in the form of Xcode (Macintosh) or build-essentials (Ubuntu)
GNU Fortran
Macintosh users must use gfortran supplied by R: ​http://r.research.att.com
​MPICH, ​HYPRE and ​PETSc
​libMesh


### Coupling
### AuxKernels
### BoundaryConditions
### Functions
### UserObjects
### Preconditioning
### Restart
### Misc
### Warnings
### Petsc 3.1 to 3.3

