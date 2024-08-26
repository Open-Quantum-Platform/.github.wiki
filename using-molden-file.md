**What Does a Molden File Contains**

> A Molden file is a vital tool in quantum chemistry, storing comprehensive data about a molecule's structure and electronic properties. It contains detailed information on the molecular geometry, including atomic coordinates and atom types, along with the basis sets used in calculations. The file also holds molecular orbital coefficients, describing how atomic orbitals combine to form molecular orbitals, as well as the energies and occupations of these orbitals. Additionally, Molden files may include electron and spin density information, normal modes of vibration for vibrational analysis, and SCF (Self-Consistent Field) convergence details. This format is primarily used for visualizing and analyzing molecular structures and electronic data within the Molden visualization software, making it an essential resource for interpreting quantum chemical calculations.

```
[input]
system=
   8   0.000000000   0.000000000  -0.041061554
   1  -0.533194329   0.533194329  -0.614469223
   1   0.533194329  -0.533194329  -0.614469223
charge=0
runtype=energy
basis=6-31g(d)
functional=bhhlyp
method=tdhf

[guess]
type=huckel

[scf]
multiplicity=3
type=rohf
save_molden=True

[tdhf]
type=mrsf
nstate=3

```

To get your calculations molden file you have to add "save_molden=True" in the [scf] section of your input and run the calculation. You will have a molden file saved in the same folder as your input. 

To use the molden file as your calculations guess, simply put type=molden and path to your molden file like file=name.molden in the [guess] section.
```
[input]
system=
   8   0.000000000   0.000000000  -0.041061554
   1  -0.533194329   0.533194329  -0.614469223
   1   0.533194329  -0.533194329  -0.614469223
charge=0
runtype=energy
basis=6-31g(d)
functional=bhhlyp
method=tdhf

[guess]
type=molden
file=name.molden

[scf]
multiplicity=3
type=rohf
save_molden=False

[tdhf]
type=mrsf
nstate=3

```

Visualizing molden files with software like ChemCraft is possible. 

[MRSF-TDDFT Energy calculation log file](MRSF-TDDFT%20Energy%20calculation%20log%20file)

[MRSF-TDDFT Energy calculation Molden file](MRSF-TDDFT%20Energy%20calculation%20Molden%20file)

[Back](Example%20Input%20Files)