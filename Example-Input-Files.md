## Ground State (S<sub>0</sub>) Energy Calculation of H<sub>2</sub>O by MRSF-TDDFT/6-31G\* with BHHLYP Functional


   ```
# Ground State (S<sub>0</sub>) Energy Calculation of H<sub>2</sub>O by MRSF-TDDFT/6-31G\* with BHHLYP Functional
[input]
system=
 8        0.447604201      0.612029479     -0.202683075
 1       -0.449170155      0.780027039     -0.457558173
 1        0.980626115      0.986327433     -0.890562004
charge=0
multiplicity=3
basis=6-31g*
method=tdhf
functional=bhhlyp

[guess]
type=huckel

[scf]
type=rohf

[tdhf]
type=mrsf
gradient=True
nstate=2
target=1
   ```

[Going back to Users' Guides](User%20Documentation)

[Going back to Main](Open%20Quantum%20Platform%20Documentation)