<div align="center">

# An Example of a MRSF-TDDFT Energy Calculation

</div>

<div style="margin: 20px; padding: 20px; border: 2px solid #2c3e50; border-radius: 10px; background-color: #ecf0f1;">

<pre>
<code>
<b>[input]</b>
system=
   8   0.000000000   0.000000000  -0.041061554
   1  -0.533194329   0.533194329  -0.614469223
   1   0.533194329  -0.533194329  -0.614469223
charge=0
runtype=energy
basis=6-31gs
functional=bhhlyp
method=tdhf

<b>[guess]</b>
type=huckel

<b>[scf]</b>
multiplicity=3
type=rohf

<b>[tdhf]</b>
type=mrsf
nstate=3
</code>
</pre>

</div>

<div style="margin-top: 20px;">

## <b>[input] Section</b>

- **system**: This is the coordination of your system. Coordination can be achieved through two primary methods for OQP. The first method employs the Standard Cartesian format, as illustrated. The second method utilizes the .XYZ format, which can be specified by saving your coordination details in a .XYZ file within your input folder and referencing it directly in your input file.

- **charge**: The total charge of the system. A value of 0 indicates a neutral molecule.

- **runtype**: Specifies the type of calculation as energy, focusing on determining the electronic energy of the molecule.

- **basis**: The basis set used for the calculation, 6-31gs. This is a split-valence basis set with polarization functions on heavy atoms, offering a balance between accuracy and computational cost.

- **functional**: Specifies the DFT functional, bhhlyp, a hybrid functional known for good performance across various systems.

- **method**: Indicates the computational method, tdhf for time-dependent Hartree-Fock.

</div>

<div style="margin-top: 20px;">

## <b>[guess] Section</b>

- **type**: The initial guess for the molecular orbitals, huckel, which is effective for a variety of molecular systems.

</div>

<div style="margin-top: 20px;">

## <b>[scf] Section</b>

- **multiplicity**: The system's multiplicity, indicating a triplet state (S=1) for potentially open-shell configurations.

- **type**: The SCF calculation type, rohf for Restricted Open-Shell Hartree-Fock, suitable for molecules with open-shell electronic configurations.

</div>

<div style="margin-top: 20px;">

## <b>[tdhf] Section</b>

- **type**: Specifies mrsf for mixed-reference spin-flip, an advanced approach for accurately describing excited states.

- **nstate**: The number of states for energy calculation, covering the ground state and two excited states.

</div>

<div style="margin-top: 20px; text-align: right;">

# An Example of a MRSF-TDDFT Gradient Calculation

</div>

<div style="margin: 20px; padding: 20px; border: 2px solid #2c3e50; border-radius: 10px; background-color: #ecf0f1;">

<pre>
<code>
<b>[input]</b>
system=
   8   0.000000000   0.000000000  -0.041061554
   1  -0.533194329   0.533194329  -0.614469223
   1   0.533194329  -0.533194329  -0.614469223
charge=0
runtype=grad
basis=6-31gs
functional=bhhlyp
method=tdhf

<b>[guess]</b>
type=huckel

<b>[scf]</b>
multiplicity=3
type=rohf

<b>[tdhf]</b>
type=mrsf
nstate=3

<b>[properties]</b>
grad=3
</code>
</pre>

</div>

<div style="margin-top: 20px;">

## <b>[input] Section</b>

- **runtype**: Specifies the type of calculation, <i>grad</i> in this case. This means the calculation aims to compute the gradients of the energy with respect to the atomic positions, which are essential for understanding the forces experienced by the atoms and for subsequent molecular dynamics simulations or geometry optimizations.

</div>

<div style="margin-top: 20px;">

## <b>[properties] Section</b>

- **grad**: Specifies that the gradient calculation will be performed for the third state, likely referring to one of the excited states.

</div>

<div style="margin-top: 20px; text-align: right;">

[Back to Quantum Chemistry Documentation](Quantum%20Chemistry%20Documentation)

</div>
