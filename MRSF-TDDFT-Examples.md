## MRSF-TDDFT Energy calculation 

```

 14 [input]
 15 system=
 16    8   0.000000000   0.000000000  -0.041061554
 17    1  -0.533194329   0.533194329  -0.614469223
 18    1   0.533194329  -0.533194329  -0.614469223
 19 charge=0
 20 runtype=energy
 21 basis=6-31gs
 22 functional=bhhlyp
 23 method=tdhf
 24
 25 [guess]
 26 type=huckel
 27
 28 [scf]
 29 multiplicity=3
 30 type=rohf
 31
 32 [tdhf]
 33 type=mrsf
 34 nstate=3

```





[Back](Quantum Chemistry Documentation)