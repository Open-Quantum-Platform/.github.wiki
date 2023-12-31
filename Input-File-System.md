The input file of OQP utilizes the Python ini-style config. (https://docs.python.org/3/library/configparser.html) Input is divided into several groups:

- \[input\] : Description of the molecular system and Quantum Chemical method

> system : Atomic Numbers and XYZ coordindate
> charge=0
> multiplicity=3
> basis=6-31gs
> method=hf
> functional=bhhlyp
 

- \[guess\] : Initial guess

```
type=huckel
```

- \[scf\] : Options of Self-Consistent Field methods of HF and DFT

```
type=rohf
```

- \[tdhf\] : Options of linear response theories such as TDDFT, SF-TDDFT and MRSF-TDDFT

```
type=mrsf
nstate=5
```

- \[dftgrid\] : Options of Numerical Grids

```
type=mrsf
nstate=5
```