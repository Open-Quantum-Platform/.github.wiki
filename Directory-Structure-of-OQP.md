<pre>
 File/Folder Name                                  Description
---------------------------------------------------------------------------------------------------
 OQP                                               source codes folder
  |--CMakeLists.txt                                CMake list file
  |--README.md                                     main README file
  |
  |--basis_sets                                    basis set file folder 
  |
  |--bin                                           special script folder
  |
  |--cmake                                         cmake setting folder
  |
  |--examples                                      example input files
  |   |--DFT                                       example folder of DFT calculations
  |   |--HESS                                      example folder of Hessian calculations
  |   |--HF                                        example folder of HF calculations
  |   |--MRSF-TDDFT                                example folder of MRSF-TDDFT calculations
  |   |--OPT                                       example folder of Geom. Opt. calculations
  |   |--SF-TDDFT                                  example folder of SF-TDDFT calculations
  |   |--TDDFT                                     example folder of TDDFT calculations
  |   |--TDHF                                      example folder of TDHF calculations
  |    `-other                                     example folder of quick test calculations
  |                       
  |--external                                      folders of external libraries
  |   |--fprettify                                 fprettify folder
  |   |--libint                                    libint folder
  |   |--libtagarray                               tagarray folder
  |    `-libxc                                     libXC folder
  |
  |--include                                       folder of header file
  |
  |--lib                                           folder of oqp library
  |
  |--pyoqp                                         pyOQP folder
  |   |--oqp                                       main python script folder 
  |       |--library                               thermodynamics ensemble manager
  |       |--molden                               thermodynamics ensemble manager
  |       |--molecule                               thermodynamics ensemble manager
  |       |--periodic_table                               thermodynamics ensemble manager
  |        `-utils                               thermodynamics ensemble manager
  |      
  |    --single_point.py                           single point calculation
  |   |--hop_probability.py                        surface hopping probability calculation
  |--source                                      ab initio molecular dynamics code folder
  |   |--aimd.py                                   molecular dynamics class
  |   |--mixaimd.py                                ML-QC hybrid molecular dynamics class
  |   |--single_point.py                           single point calculation
  |   |--hop_probability.py                        surface hopping probability calculation

  |--tests                                     ab initio molecular dynamics code folder
  |   |--aimd.py                                   molecular dynamics class
  |   |--mixaimd.py                                ML-QC hybrid molecular dynamics class
  |   |--single_point.py                           single point calculation
  |   |--hop_probability.py                        surface hopping probability calculation  
  |--tools                                      ab initio molecular dynamics code folder
  |   |--aimd.py                                   molecular dynamics class
  |   |--mixaimd.py                                ML-QC hybrid molecular dynamics class
  |   |--single_point.py                           single point calculation
  |   |--hop_probability.py                        surface hopping probability calculation
  |--lib                                      ab initio molecular dynamics code folder
  |   |--aimd.py                                   molecular dynamics class
  |   |--mixaimd.py                                ML-QC hybrid molecular dynamics class
  |   |--single_point.py                           single point calculation
  |   |--hop_probability.py                        surface hopping probability calculation

  |   |--reset_velocity.py                         velocity adjustment functions
  |   |--verlet.py                                 velocity verlet method
  |   |--Ensembles                                 thermodynamics control code folder
  |   |   |--ensemble.py                           thermodynamics ensemble manager
  |   |   |--microcanonical.py                     microcanonical ensemble
  |   |    `-thermostat.py                         canonical ensemble
  |   |
  |    `-Propagators                               electronic propagation code folder
  |       |--surface_hopping.py                    surface hopping manager
  |       |--fssh.pyx                              fewest switches surface hopping method
  |       |--gsh.py                                generalized surface hopping method
  |        `-tsh_helper.py                         trajectory surface hopping tools
  |
   `-Utils                                         utility folder
      |--aligngeom.py                              geometry aligment and comparison functions
      |--coordinates.py                            coordinates writing functions
      |--read_tools.py                             index reader
      |--bonds.py                                  bond length library
      |--sampling.py                               initial condition sampling functions
      |--timing.py                                 timing functions
       `-logo.py                                   logo and credits
</pre>

[Going back to Developer Documentation](Developer's%20Documentation)