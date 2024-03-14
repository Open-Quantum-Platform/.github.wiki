## An Examples of a Restricted Hartree-Fock(RHF) DFT Energy calculation 
```
[input]
system=
   8   0.000000000   0.000000000  -0.041061554
   1  -0.533194329   0.533194329  -0.614469223
   1   0.533194329  -0.533194329  -0.614469223
charge=0
runtype=energy
functional=bhhlyp
basis=6-31gs
method=hf

[guess]
type=huckel

[scf]
multiplicity=1
type=rhf

[dftgrid]
rad_type=becke
```

## An Examples of a Restricted Hartree-Fock(RHF) DFT Gradient calculation 
```
[input]
system=
   8   0.000000000   0.000000000  -0.041061554
   1  -0.533194329   0.533194329  -0.614469223
   1   0.533194329  -0.533194329  -0.614469223
charge=0
basis=6-31gs
runtype=grad
functional=bhhlyp
method=hf

[guess]
type=huckel

[scf]
multiplicity=1
type=rhf

[properties]
grad=0

[dftgrid]
rad_type=becke
```

## An Examples of a Restricted open-shell Hartree–Fock(ROHF) DFT Energy calculation 
```
[input]
system=
   8   0.000000000   0.000000000  -0.041061554
   1  -0.533194329   0.533194329  -0.614469223
   1   0.533194329  -0.533194329  -0.614469223
charge=0
basis=6-31gs
runtype=energy
functional=bhhlyp
method=hf

[guess]
type=huckel

[scf]
multiplicity=3
type=rohf

[dftgrid]
rad_type=becke
```

## An Examples of a Restricted open-shell Hartree–Fock(ROHF) DFT Gradient calculation 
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
method=hf

[guess]
type=huckel

[scf]
multiplicity=3
type=rohf

[properties]
grad=0

[dftgrid]
rad_type=becke
```

## An Examples of a RUnrestricted Hartree–Fock(UHF) DFT Energy calculation 
```
[input]
system=
   8   0.000000000   0.000000000  -0.041061554
   1  -0.533194329   0.533194329  -0.614469223
   1   0.533194329  -0.533194329  -0.614469223
charge=0
runtype=energy
basis=6-31gs
functional=bhhlyp
method=hf

[guess]
type=huckel

[scf]
multiplicity=3
type=uhf

[dftgrid]
rad_type=becke
```

## An Examples of a RUnrestricted Hartree–Fock(UHF) DFT Gradient calculation 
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
method=hf

[guess]
type=huckel

[scf]
multiplicity=3
type=uhf

[properties]
grad=0

[dftgrid]
rad_type=becke
```




[Back](Quantum Chemistry Documentation)