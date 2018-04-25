To build the code on NERSC:

<ol>
        <li> Set the following environmental parameters (you can include those lines into your source file, e.g., .cshrc.ext) <br />
                module swap PrgEnv-intel PrgEnv-gnu <br />
                module load cray-hdf5-parallel <br />
                setenv CC cc <br />
                setenv CXX CC <br />
                setenv F77 ftn <br />
                setenv CPP cpp <br />

Note: for Bash, use 'export CC="cc"' etc.

<li>Build hypre (see COGENT/hypre-2.9.0/INSTALL for details). <br />
cd COGENT/hypre-2.9.0b/src <br />
make distclean (if need to clean previous build data)   <br />
./configure <br />
make -j32 install <br />

<li>After building hypre, make sure that HYPRE_LOC variable in COGENT/exec/GNUmakefile.multidim points to the hypre installation directory. <br />
If you run hypre configure script without the prefix flag option (as in the instructions above), you should edit manually the file COGENT/exec/GNUmakefile.multidim and set HYPRE_LOC = ../hypre-2.9.0b/src/hypre

<li>Save the contents of the file linked here <a href="https://portal.nersc.gov/project/edge_mdl/cogent_files/makefiles/Make.defs.nersc">Make.defs.nersc </a> as Chombo/lib/mk/Make.defs.local

<li>To build COGENT along with all necessary Chombo libraries, cd to COGENT/exec and run (j<#> for the number of cores per node, Cori Haswell-32, Cori KNL-68, Edison-24) <br />
        make -j32 MPI=TRUE OPT=TRUE DEBUG=FALSE 

<li>To clean up COGENT build, cd COGENT/exec and run <br />
        make realclean

<li>To clean up Chombo build, cd Chombo/lib and run <br />
        make realclean

<li>If everything builds successfully, you should see cogent.Linux.64.CC.ftn.OPT.MPI.ex executable program in COGENT/exec directory. 
        To run the program on 32 cores <br />
        srun -n32 PATH_TO_COGENT/exec/cogent.Linux.64.CC.ftn.OPT.MPI.ex input_file_name <br />
        Sample input files can be found in COGENT/sample_inputs folder.
</ol>

 <br />
 <br />
 <br />

To build the code on quartz.llnl.gov:

<ol>
<li> Run the following to add the necessary environmental variables <br />
module swap intel gcc <br />
module load hdf5-parallel <br />

<li>Build hypre (see COGENT/hypre-2.9.0/INSTALL for details). <br />
cd COGENT/hypre-2.9.0b/src <br />
make distclean (if need to clean previous build data)   <br />
./configure <br />
make install <br />
OR, for parallel build (since quartz has 36 cores per node)
make -j 36 install <br />

<li>After building hypre, make sure that HYPRE_LOC variable in COGENT/exec/GNUmakefile.multidim points to the hypre installation directory. <br />
If you run hypre configure script without the prefix flag option (as in the instructions above), you should edit manually the file COGENT/exec/GNUmakefile.multidim and set HYPRE_LOC = ../hypre-2.9.0b/src/hypre

<li>Save the linked here file <a href="https://portal.nersc.gov/project/edge_mdl/cogent_files/makefiles/Make.defs.quartz">Make.defs.quartz </a>
as Make.defs.local and copy it into Chombo/lib/mk directory.

<li>To build COGENT along with all necessary Chombo libraries, cd to COGENT/exec and run
        make -j36 MPI=TRUE OPT=TRUE DEBUG=FALSE

<li>To clean up COGENT build, cd COGENT/exec and run
        make realclean

<li>To clean up Chombo build, cd Chombo/lib and run
        make realclean

<li>If everything builds successfully, you should see cogent.Linux.64.mpicxx.gfortran.OPT.MPI.ex executable program in COGENT/exec directory.
        To run the program on 32 cores in debug queue <br />
        srun -n32 -ppdebug PATH_TO_COGENT/exec/cogent.Linux.64.CC.ftn.OPT.MPI.ex input_file_name <br />
        Sample input files can be found in COGENT/sample_inputs folder.

<li>To debug use totalview <br /> 
    totalview srun -a -n16 PATH_TO_COGENT/exec/cogent.Linux.64.mpicxx.gfortran.DEBUG.MPI.ex input_file_name <br />
</ol>


 <br />
 <br />
 <br />

To build the code on cab.llnl.gov:

<ol>
<li> Run the following to add the necessary environmental variables <br />
use gcc-4.7.4p <br />
use mvapich2-gnu-2.1 <br />
use hdf5-gnu-parallel-mvapich2-1.8.10 <br />

<li> Build the hypre library (see COGENT/hypre-2.9.0/INSTALL for details).  <br />
cd to COGENT/hypre-2.9.0b <br />
run make distclean <br />
run ./doconfig-cab-mvapich2-gnu-2.1-opt <br />
run ./doinstall <br />

<li>Rename <a href="https://portal.nersc.gov/project/edge_mdl/cogent_files/makefiles/Make.defs.cab">Make.defs.cab </a>
into Make.defs.local and copy it into Chombo/lib/mk directory.

<li>To build COGENT along with all necessary Chombo libraries, cd to COGENT/exec and run
        make -j16 MPI=TRUE OPT=TRUE DEBUG=FALSE

<li>To clean up COGENT build, cd COGENT/exec and run
        make realclean

<li>To clean up Chombo build, cd Chombo/lib and run
        make realclean

<li>If everything builds successfully, you should see cogent.Linux.64.mpicxx.gfortran.OPT.MPI.ex executable program in COGENT/exec directory.
        To run the program on 32 cores in debug queue <br />
        srun -n32 -ppdebug PATH_TO_COGENT/exec/cogent.Linux.64.CC.ftn.OPT.MPI.ex input_file_name <br />
        Sample input files can be found in COGENT/sample_inputs folder.
</ol>


<br />
<br />
<br />

To build the code on macOS: <br />
<br />
<ol>
Some old instructions on how to build the code on Maverics
<a href="https://portal.nersc.gov/project/edge_mdl/cogent_files/InternalDocs/MavericsBuild_clang.rtf">MavericsBuildInstructions </a> <br />

<br />
<br />

More recent succesfull build on Sierra (10.12.6): <br /> 
<ol>
Chombo revision 23220; COGENT revision 1315 <br />
Fortran: gcc-4.9.2/gfortran <br />
C++: Apple LLVM version 8.1.0 (clang-802.0.41) <br />
MPI: openmpi-1.8.1 <br />
HDF5: hdf5-1.8.13 <br />
Used  <a href="https://portal.nersc.gov/project/edge_mdl/cogent_files/makefiles/Make.defs.sierra">Make.defs.sierra </a> </ol>
<br />
<br />

Recent succesfull build on High Sierra (10.13.3) using MacPorts for dependent libraries: <br /> 
<ol>
OS X High Sierra V10.13.3  <br />
Xcode Version 9.2 <br />
MaxPorts Version: 2.4.2 (installed in /opt/local) <br />

Key software from MacPorts:  <br />
mpich-devel-gcc7 @3.3a2_4+fortran+gforker  <br />
(This has mpicxx, mpif90, mpiexe)  <br />
hdf5 @1.10.2_0+clang50+cxx+hl+mpich_devel+szip <br />
zlib @1.2.11_0 <br />

Chombo version (Revision): 23287 <br />
Used  <a href="https://portal.nersc.gov/project/edge_mdl/cogent_files/makefiles/Make.defs.OSX_HSierra_MacPorts">Make.defs.OSX_HSierra_MacPorts </a> 
<br />

COGENT version (Revision): 1378 <br />
In hypre-2.9.0b, used doconfig-Darwin-gfortran-opt <br />

</ol>
</ol>
