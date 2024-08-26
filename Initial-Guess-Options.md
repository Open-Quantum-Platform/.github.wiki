** What does a JSON file contain? **

A JSON (JavaScript Object Notation) file is often used to store and exchange structured data resulting from calculations. A JSON file in this context contains a variety of information related to the molecular system under study and the results of the computational job. This includes details about the molecular geometry, such as atomic positions, bond lengths, and angles, and information on the basis sets and functional types used in the calculations.

To save the json file after the job completed you need to put "save_mol=True" in the [guess] section of input file. 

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
save_mol=True

[scf]
multiplicity=3
type=rohf

[tdhf]
type=mrsf
nstate=3

```

After that the json file will be saved in the same folder as your input line name.json. On of the best way to solve the SCF convergency problem is using json file received from a calculation to use as an initial guess. For this, you can put type=json, file=name.json, and continue_geom=True in the [guess] section to Use the structure saved in the JSON file.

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
type=json
save_mol=False
file=name.json
continue_geom=True

[scf]
multiplicity=3
type=rohf

[tdhf]
type=mrsf
nstate=3

```


**\[input\] Section**

- **system**: This is the coordination of your system, your system's coordination can be achieved through two primary methods for OpenQP. The first method employs the Standard Cartesian format, as illustrated in the provided example. The second method utilizes the .XYZ format. To leverage the .XYZ format, save your coordination details in this format within your input folder, for instance, as H2O.xyz. Subsequently, it can be easily applied by specifying system=H2O.xyz in your input file.
Here is an example of .XYZ format:
```
3
symmetry c1
O        0.000000000      0.000000000     -0.041061554
H       -0.533194329      0.533194329     -0.614469223
H        0.533194329     -0.533194329     -0.614469223
```

- **charge**: The total charge of the system. A value of 0 indicates that the molecule is neutral, with no net charge.

- **runtype**: Specifies the type of calculation. energy means that the computation aims to determine the electronic energy of the molecule without performing geometry optimization or calculating properties like gradients or Hessians.

- **basis**: The basis set used for the calculation, 6-31gs in this case. The 6-31gs is a split-valence basis set with polarization functions on heavy atoms, designed to provide a good balance between accuracy and computational cost. You can find all of the basis-sets supported by OpenQP within the basis_set folder. Note that the basis-set file names are like 6-31g* -> 6-31g(d), 6-31g** -> 6-31g(d,p) so there are no * at all. 
 
- **functional**: Specifies the DFT functional to be used. bhhlyp is a hybrid functional that combines Hartree-Fock exchange with B88 exchange and LYP correlation. It's known for its good performance in a variety of systems.

- **method**: Indicates the computational method, tdhf for time-dependent Hartree-Fock.


**[scf] Section**

- **multiplicity**: The multiplicity of the system, given by 2S+1 where S is the total spin angular momentum. A multiplicity of 3 suggests a triplet state (S=1), indicating unpaired electrons and a potentially open-shell configuration.

- **type**: The SCF calculation type, rohf for Restricted Open-Shell Hartree-Fock. ROHF methods are used for molecules with open-shell electronic configurations, providing a way to handle both closed-shell (paired electrons) and open-shell (unpaired electrons) components of the wavefunction.

![image](uploads/7da386d268a1ae7b325dfc44a73a362b/image.png)

**[tdhf] Section**

- **type**: The type of time-dependent calculation, mrsf for mixed-reference spin-flip. This advanced approach is designed to accurately describe excited states, particularly those involving changes in electron spin states. It allows for the treatment of systems where single-reference methods might fail, especially for complex excited-state phenomena.

- **nstate**: The number of states for which the energy will be calculated, including the ground state. A value of 3 means the calculation will cover the ground state and two excited states, providing insight into the low-lying electronic excitations of the molecule.


[Back](Example%20Input%20Files)