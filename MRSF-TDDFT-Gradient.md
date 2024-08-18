## An Examples of a MRSF-TDDFT Gradient calculation

```
[input]
system=
   8   0.000000000   0.000000000  -0.041061554
   1  -0.533194329   0.533194329  -0.614469223
   1   0.533194329  -0.533194329  -0.614469223
charge=0
runtype=grad
basis=6-31gs
functional=bhhlyp
method=tdhf

[guess]
type=huckel

[scf]
multiplicity=3
type=rohf

[tdhf]
type=mrsf
nstate=3

[properties]
grad=3
```
**\[input\] Section**

- **runtype**: Specifies the type of calculation, grad in this case. This means the calculation aims to compute the gradients of the energy with respect to the atomic positions, which are essential for understanding the forces experienced by the atoms and for subsequent molecular dynamics simulations or geometry optimizations.


**[properties] Section**

- **grad**: Specifies that the gradient calculation will be performed for the third state, likely referring to one of the excited states.

[Back](Example%20Input%20Files)