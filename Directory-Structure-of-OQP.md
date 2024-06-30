<pre>
 File/Folder Name                                  Description
---------------------------------------------------------------------------------------------------
 OQP                                               source codes folder
  |--CMakeLists.txt                                CMake list file
  |--README.md                                     main README file
  |
  |--basis_sets                                    basis set files  
  |
  |--bin                                           special scripts
  |
  |--cmake                                         cmake settings
  |
  |--examples                                      example input files
  |   |--DFT                                       examples of DFT calculations
  |   |--HESS                                      examples of Hessian calculations
  |   |--HF                                        examples of HF calculations
  |   |--MRSF-TDDFT                                examples of MRSF-TDDFT calculations
  |   |--OPT                                       examples of Geom. Opt. calculations
  |   |--SF-TDDFT                                  examples of SF-TDDFT calculations
  |   |--TDDFT                                     examples of TDDFT calculations
  |   |--TDHF                                      examples of TDHF calculations
  |    `-other                                     examples of quick test calculations
  |                       
  |--external                                      folders of external libraries
  |   |--aimd.py                                   molecular dynamics class
  |   |--mixaimd.py                                ML-QC hybrid molecular dynamics class
  |   |--single_point.py                           single point calculation
  |   |--hop_probability.py                        surface hopping probability calculation
  |--include                                      ab initio molecular dynamics code folder
  |   |--aimd.py                                   molecular dynamics class
  |   |--mixaimd.py                                ML-QC hybrid molecular dynamics class
  |   |--single_point.py                           single point calculation
  |   |--hop_probability.py                        surface hopping probability calculation
  |--lib                                      ab initio molecular dynamics code folder
  |   |--aimd.py                                   molecular dynamics class
  |   |--mixaimd.py                                ML-QC hybrid molecular dynamics class
  |   |--single_point.py                           single point calculation
  |   |--hop_probability.py                        surface hopping probability calculation
  |--pyoqp                                      ab initio molecular dynamics code folder
  |   |--aimd.py                                   molecular dynamics class
  |   |--mixaimd.py                                ML-QC hybrid molecular dynamics class
  |   |--single_point.py                           single point calculation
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