## An Examples of a Restricted Hartree–Fock(RHF) DFT Optimization calculation 
```
[input]
system=
   O  -0.0000000000   0.0000000000  -0.0410615540
   H  -0.5331943294   0.5331943294  -0.6144692230
   H   0.5331943294  -0.5331943294  -0.6144692230
charge=0
functional=bhhlyp
basis=6-31g*
runtype=optimize
method=hf

[scf]
type=rhf
multiplicity=1

[optimize]
istate=0
```

## An Examples of a MRSF-TDDFT Optimization calculation 
```
[input]
system=
   O  -0.0000000000   0.0000000000  -0.0410615540
   H  -0.5331943294   0.5331943294  -0.6144692230
   H   0.5331943294  -0.5331943294  -0.6144692230
charge=0
functional=bhhlyp
basis=6-31g*
runtype=optimize
method=tdhf

[scf]
type=rohf
multiplicity=3

[tdhf]
type=mrsf
nstate=2

[optimize]
istate=1
```

## An Examples of a MRSF-TDDFT Minimum Energy Path(MEP) Optimization calculation 
```
[input]
system=
 C       -1.795088763      0.000123456     -1.451300047
 C       -1.795088763      0.000006782     -0.121142047
 H       -1.814929585      0.922236408     -2.025683763
 H       -1.788852366     -0.923335017     -2.024225748
 H       -1.807520960      0.923298955      0.451740825
 H       -1.790072549     -0.927319218      0.445324378
runtype=mep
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
maxit=100
mep_maxit=2
istate=2
energy_shift=1e-3
step_size=0.1
step_tol=0.01
rmsd_grad=3e-3
max_grad=5e-3
```

## An Examples of a MRSF-TDDFT Minimum Energy Conical Intersection(MECI) Optimization calculation 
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
maxit=50
istate=1
jstate=2
energy_shift=1e-5
energy_gap=1e-4
rmsd_grad=5e-4
max_grad=1e-3
```



[Back](Quantum Chemistry Documentation)