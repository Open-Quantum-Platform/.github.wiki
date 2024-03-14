<div align="center">

# An Example of a SF-TDDFT Energy Calculation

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
type=sf
nstate=3
</code>
</pre>

</div>

<div style="margin-top: 20px;">

## <b>[input] Section</b>

- **system**: This is the coordination of your system, your system's coordination can be achieved through two primary methods for OQP. The first method employs the Standard Cartesian format, as illustrated in the provided example. The second method utilizes the .XYZ format. To leverage the .XYZ format, save your coordination details in this format within your input folder, for instance, as H2O.xyz. Subsequently, it can be easily applied by specifying system=H2O.xyz in your input file.

- **charge**: The total charge of the system. A value of 0 indicates that the molecule is neutral, with no net charge.

- **runtype**: Specifies the type of calculation. energy means that the computation aims to determine the electronic energy of the molecule without performing geometry optimization or calculating properties like gradients or Hessians.

- **basis**: The basis set used for the calculation, 6-31gs in this case. The 6-31gs is a split-valence basis set with polarization functions on heavy atoms, designed to provide a good balance between accuracy and computational cost. You can find all of the basis-sets supported by OQP within the basis_set folder.

- **functional**: Specifies the DFT functional to be used. bhhlyp is a hybrid functional that combines Hartree-Fock exchange with B88 exchange and LYP correlation. It's known for its good performance in a variety of systems.

- **method**: Indicates the computational method, tdhf for time-dependent Hartree-Fock.

</div>

<div style="margin-top: 20px;">

## <b>[guess] Section</b>

- **type**: The initial guess for the molecular orbitals. huckel suggests using a simple Hückel molecular orbital (HMO) theory-based guess, which is particularly useful for π-conjugated systems but can serve as a starting point for various molecular systems.

</div>

<div style="margin-top: 20px;">

## <b>[scf] Section</b>

- **multiplicity**: The multiplicity of the system, given by 2S+1 where S is the total spin angular momentum. A multiplicity of 3 suggests a triplet state (S=1), indicating unpaired electrons and a potentially open-shell configuration.

- **type**: The SCF calculation type, rohf for Restricted Open-Shell Hartree-Fock. ROHF methods are used for molecules with open-shell electronic configurations, providing a way to handle both closed-shell (paired electrons) and open-shell (unpaired electrons) components of the wavefunction.

</div>

<div style="margin-top: 20px;">

## <b>[tdhf] Section</b>

- **type**: The sf (spin-flip) type denotes a focus on spin-flip transitions, where an electron changes its spin state from up to down or vice versa. This approach is particularly valuable for studying systems with open-shell character and for exploring excited states that are accessible through such spin transitions.

- **nstate**: The number of states for which the energy will be calculated, including the ground state. A value of 3 means the calculation will cover the ground state and two excited states, providing insight into the low-lying electronic excitations of the molecule.

</div>



<div align="center">

# An Example of a SF-TDDFT Gradient Calculation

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
type=sf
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
