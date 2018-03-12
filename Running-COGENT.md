Running COGENT on Cori at NERSC
***
1. Running the GAM example:
* mkdir RUNS; cd RUNS
* mkdir gam; cd gam
* cp PATH_TO_COGENT/sample_inputs/gam/gam.in .
* ln -s PATH_TO_COGENT/exec/cogent.Linux.64.CC.ftn.OPT.MPI.ex.j32 cogent.ex
* salloc -N 1 -q interactive -C haswell -t 00:30:00 -L SCRATCH
* srun -n32 cogent.ex gam.in
