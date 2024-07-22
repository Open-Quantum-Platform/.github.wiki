```
[input]
basis=6-31g*
functional=bhhlyp
method=tdhf
runtype=energy
system=ref.xyz

[guess]
save_mol=True
continue_geom=False

[scf]
type=rohf
multiplicity=3
save_molden=True

[dftgrid]
rad_npts=96
ang_npts=302

[tdhf]
type=mrsf
multiplicity=1
nstate=5
tlf=2

[properties]
export=True
```