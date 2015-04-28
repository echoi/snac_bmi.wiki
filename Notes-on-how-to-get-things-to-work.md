* pythia-0.8's config file creates sysconfig.pyc and it screws up the pythong setting of the system. Removing it seems to get the system to work again but needs verification or side effects.

* configure: error: header <mpi.h> not found; check MPIINCLUDES
  * occurring only on OS X Yosemite (not on Mountain Lion.) Compatibility issue?