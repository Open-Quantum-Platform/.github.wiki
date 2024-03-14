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

[Back](Quantum Chemistry Documentation)