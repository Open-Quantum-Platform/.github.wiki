## Download Test Examples

To download test examples, use the following command:

```bash
git clone ssh://git@qchemlab.knu.ac.kr:21022/KNU-QChem-Group/oqp-inputs.git
```

## Geometry Optimization of Thymine S<sub>1</sub> State with MRSF-TDDFT/BHHLYP/6-31g\*

To perform a geometry optimization of thymine in the S<sub>1</sub> state using MRSF-TDDFT with the BHHLYP functional and a 6-31g\* basis set, use the following input:

```
[input]
system=
      6    -6.298413601     3.394803304     0.000092490
      6    -5.051323881     2.640861589     0.000178044
      6    -5.124634576     1.301602728     0.000085343
      6    -7.545603006     1.245714969    -0.000174842
      6    -3.771909660     3.409409833     0.000447049
      7    -6.318362241     0.626010001    -0.000066167
      7    -7.453043129     2.615499677    -0.000128777
      8    -8.587214117     0.641406006    -0.000302188
      8    -6.373944108     4.600513266     0.000162168
      1    -6.346899596    -0.374712075    -0.000078249
      1    -8.325999713     3.112315457    -0.000219698
      1    -2.914621156     2.742822674    -0.001266469
      1    -3.708581161     4.054125589     0.873505670
      1    -3.710004795     4.056883149    -0.870645931
      1    -4.247675336     0.677985642     0.000145512
runtype=optimize
charge=0
method=tdhf
functional=bhhlyp
basis=6-31g*

[scf]
type=rohf
multiplicity=3

[tdhf]
type=mrsf
nstate=3

[optimize]
lib=dlfind
istate=2

[dlfind]
icoord=3
```

## MECI Search Between S<sub>1</sub> and S<sub>0</sub> States of Ethylene with MRSF-TDDFT/BHHLYP/6-31g\*

To perform a Minimum Energy Conical Intersection (MECI) search between the S<sub>1</sub> and S<sub>0</sub> states of ethylene using MRSF-TDDFT with the BHHLYP functional and a 6-31g\* basis set, use the following input:

```
[input]
system=
 C          -1.6699351346837055       0.1537249235528157      -1.5459803491111643
 C          -1.8079415266835852      -0.0386075716896284      -0.1602069788110266
 H          -2.6609567768367581       0.2572290722092156      -2.0290359598415040
 H          -1.2898503996116444      -0.7568524635289917      -2.0470428696820342
 H          -1.3096398768036397       0.6557118321425524       0.5396052278505126
 H          -2.3820842951209360      -0.7983813277099963       0.4308517619153288
runtype=meci
functional=bhhlyp
charge=0
method=tdhf
basis=6-31g*

[scf]
type=rohf
maxit=50
multiplicity=3

[tdhf]
type=mrsf
nstate=5

[optimize]
optimizer=bfgs
maxit=30
istate=1
jstate=2
energy_shift=1e-5
energy_gap=1e-4
rmsd_grad=5e-4
max_grad=1e-3
```


[Going back to Users' Guides](User%20Documentation)

[Going back to Main](Open%20Quantum%20Platform%20Documentation)