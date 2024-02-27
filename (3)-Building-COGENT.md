### To build the code on NERSC:

<ol>
        <li> Set the following environmental parameters (you can include those lines into your source file, e.g., .cshrc.ext) <br />
                module swap PrgEnv-intel PrgEnv-gnu <br />
                module load cray-hdf5-parallel <br />
                setenv CC cc <br />
                setenv CXX CC <br />
                setenv F77 ftn <br />
                setenv CPP cpp <br />

Note: for Bash, use 'export CC="cc"' etc.

<li>Build hypre (see COGENT/hypre/INSTALL for details). <br />
cd COGENT/hypre/src <br />
make distclean (if need to clean previous build data)   <br />
./configure --enable-maxdim=5 <br />
make -j16 install <br />

Note: using more that 16 parallel threads can slow down or even freeze other users who are sharing the same Node, since the total number of threads is 32.

<li>After building hypre, make sure that HYPRE_LOC variable in COGENT/exec/GNUmakefile.multidim points to the hypre installation directory. <br />
If you run hypre configure script without the prefix flag option (as in the instructions above), you should edit manually the file COGENT/exec/GNUmakefile.multidim and set HYPRE_LOC = ../hypre/src/hypre

<li>Save the contents of the file linked here <a href="https://portal.nersc.gov/project/edge_mdl/cogent_files/makefiles/Make.defs.nersc">Make.defs.nersc </a> as Chombo/lib/mk/Make.defs.local
In Make.defs.local, pay attention to the line<br />
HDF5_DIR = /opt/cray/pe/hdf5-parallel/1.10.2.0/gnu/8.2/<br />
NERSC team updates cray/hdf5-parallel module from time to time, thus, the version 1.10.2.0 might be outdated. Check the folder /opt/cray/pe/hdf5-parallel for the available versions and make changes if needed.

<li>To build COGENT along with all necessary Chombo libraries, cd to COGENT/exec and run (j<#> for the number of cores per node, Cori Haswell-32, Cori KNL-68) <br />
        make -j16 MPI=TRUE OPT=TRUE DEBUG=FALSE 

<li>To clean up COGENT build, cd COGENT/exec and run <br />
        make realclean

<li>To clean up Chombo build, cd Chombo/lib and run <br />
        make distclean

<li>If everything builds successfully, you should see cogent.Linux.64.CC.ftn.OPT.MPI.ex executable program in COGENT/exec directory. 
        To run the program on 32 cores <br />
        srun -n32 PATH_TO_COGENT/exec/cogent.Linux.64.CC.ftn.OPT.MPI.ex input_file_name <br />
        Sample input files can be found in COGENT/sample_inputs folder.
</ol>

 <br />
 <br />
 <br />

### To build the code on quartz.llnl.gov:

<ol>
<li> Run the following to add the necessary environmental variables <br />
module load gcc/12.1.1 <br />
module load mvapich2/2.3.7 <br />
<!-- module swap intel gcc <br />
module load hdf5-parallel <br />
-->

<li>Build hypre (see COGENT/hypre/INSTALL for details). <br />
cd COGENT/hypre/src <br />
make distclean (if need to clean previous build data)   <br />
./configure CC=mpicc CXX=mpicxx --enable-maxdim=5
<br />
make install <br />
OR, for parallel build (since quartz has 36 cores per node)
make -j16 install <br />

<li>After building hypre, make sure that HYPRE_LOC variable in COGENT/exec/GNUmakefile.multidim points to the hypre installation directory. <br />
If you run hypre configure script without the prefix flag option (as in the instructions above), you should edit manually the file COGENT/exec/GNUmakefile.multidim and set HYPRE_LOC = ../hypre/src/hypre

<li>Save the linked here file <a href="https://github.com/LLNL/COGENT/blob/master/Chombo_Makefile/Make.defs.quartz.new">Make.defs.quartz.new</a>
<!-- <a href="https://portal.nersc.gov/project/edge_mdl/cogent_files/makefiles/Make.defs.quartz">Make.defs.quartz </a> -->
as Make.defs.local and copy it into Chombo/lib/mk directory.

<li>To build COGENT along with all necessary Chombo libraries, cd to COGENT/exec and run <br />
        make -j16 MPI=TRUE OPT=TRUE DEBUG=FALSE

<li>To clean up COGENT build, cd COGENT/exec and run
        make realclean

<li>To clean up Chombo build, cd Chombo/lib and run
        make distclean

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


### To build the code on singe.llnl.gov:

<ol>
<li> Run the following to add the necessary environmental variables <br />
module load gcc/9.1.0 <br />
module load hdf5 <br />
module load mpi/mpich <br />

Note: other versions of gcc can be used too, however, make sure that they support mpi.

<li>Build hypre (see COGENT/hypre/INSTALL for details). <br />
cd COGENT/hypre/src <br />
make distclean (if need to clean previous build data)   <br />
./configure CC=mpicc CXX=mpicxx --enable-maxdim=5
<br />
make install <br />
OR, for parallel build (since singe has 32 cores per node)
make -j16 install <br />

<li>After building hypre, make sure that HYPRE_LOC variable in COGENT/exec/GNUmakefile.multidim points to the hypre installation directory. <br />
If you run hypre configure script without the prefix flag option (as in the instructions above), you should edit manually the file COGENT/exec/GNUmakefile.multidim and set HYPRE_LOC = ../hypre/src/hypre

<li>Save the linked here file <a href="https://github.com/LLNL/COGENT/blob/master/Chombo_Makefile/Make.defs.singe">Make.defs.singe</a>
as Make.defs.local and copy it into Chombo/lib/mk directory.

<li>To build COGENT along with all necessary Chombo libraries, cd to COGENT/exec and run <br />
        make -j16 MPI=TRUE OPT=TRUE DEBUG=FALSE

<li>To clean up COGENT build, cd COGENT/exec and run
        make realclean

<li>To clean up Chombo build, cd Chombo/lib and run
        make distclean

<li>If everything builds successfully, you should see cogent.Linux.64.mpicxx.gfortran.OPT.MPI.ex executable program in COGENT/exec directory.
        To run the program on 32 cores in debug queue <br />
        srun -n32 -ppdebug PATH_TO_COGENT/exec/cogent.Linux.64.mpicxx.gfortran.OPT.MPI.ex input_file_name <br />
        Sample input files can be found in COGENT/sample_inputs folder.

<li>To debug use totalview <br /> 
    totalview srun -a -n16 PATH_TO_COGENT/exec/cogent.Linux.64.mpicxx.gfortran.DEBUG.MPI.ex input_file_name <br />
</ol>


 <br />
 <br />
 <br />


### To build the code on cab.llnl.gov:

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

<li>To build COGENT along with all necessary Chombo libraries, cd to COGENT/exec and run <br />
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

### To build the code on macOS: <br />
<br />
<ol>
Instructions for how to build COGENT on Sonoma macOS with GCC and OpenMPI compilers build from source (does not require sudo privileges) 
<a href="https://portal.nersc.gov/project/edge_mdl/cogent_files/InternalDocs/MontereyBuild_GCC.rtf">MontereyBuildInstructions </a> 
(used <a href="https://portal.nersc.gov/project/edge_mdl/cogent_files/makefiles/Make.defs.OSX_Monterey_Brew">Make.defs.OSX_Monterey_Brew </a> for Chombo Make.defs.local)
<br />

<br />
Instructions for how to build the code on Monterey with GCC
<a href="https://portal.nersc.gov/project/edge_mdl/cogent_files/InternalDocs/MontereyBuild_GCC.rtf">MontereyBuildInstructions </a> 
(used <a href="https://portal.nersc.gov/project/edge_mdl/cogent_files/makefiles/Make.defs.OSX_Monterey_Brew">Make.defs.OSX_Monterey_Brew </a> for Chombo Make.defs.local)
<br />

<br />
Instructions for how to build COGENT on Catalina macOS with GCC and OpenMPI compilers build from source (does not require sudo privileges)
<a href="https://portal.nersc.gov/project/edge_mdl/cogent_files/InternalDocs/CatalinaBuild_GCC.rtf">CatalinaBuildInstructions </a> 
(used <a href="https://portal.nersc.gov/project/edge_mdl/cogent_files/makefiles/Make.defs.OSX_Catalina_gcc">Make.defs.OSX_Catalina_gcc </a> for Chombo Make.defs.local)
<br />

<br />
Old instructions on how to build the code on Maverics
<a href="https://portal.nersc.gov/project/edge_mdl/cogent_files/InternalDocs/MavericsBuild_clang.rtf">MavericsBuildInstructions </a> <br />
<br />

Succesfull build on Sierra (10.12.6): <br /> 
<ol>
Chombo revision 23220; COGENT revision 1315 <br />
Fortran: gcc-4.9.2/gfortran <br />
C++: Apple LLVM version 8.1.0 (clang-802.0.41) <br />
MPI: openmpi-1.8.1 <br />
HDF5: hdf5-1.8.13 <br />
Used  <a href="https://portal.nersc.gov/project/edge_mdl/cogent_files/makefiles/Make.defs.sierra">Make.defs.sierra </a> </ol>
<br />
<br />

Succesfull build on High Sierra (10.13.3) using MacPorts for dependent libraries: <br /> 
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

COGENT build instructions for High Sierra using: <br />
<ol>
OS X High Sierra V 10.13.6 <br />
Xcode Version 10.1 <br />
OpenMPI 4.0.0 <br />
HDF5-1.10.4 <br />
gfortran 8.1.0 <br />
zlib 1.2.11, gawk 4.2.1 from MacPorts <br />

Chombo revision 23518, COGENT revision 1507 <br />

OpenMPI should be configured and built after gfortran installation, and should be configured with MPI-1 compatibility (`--enable-mpi1-compatibility`) <br />

HDF5 should be built from gzipped download from HDF5 website, NOT from zipped version (wrong end-of-line markers).   It should be built with `--enable-fortran` and `--enable-parallel` flags. It is suggested to set a number of environment variables prior to configuring:
Set CC, FC, F77, F90, and F9X to the paths to openmpi’s mpicc, mpifort, mpif77, mpif90, and mpifort executables, plus the following (csh/tcsh syntax):<br />
`setenv FFLAGS "-I/usr/local/openmpi4/include"`<br />
`setenv CFLAGS "-I/usr/local/openmpi4/include"`<br />
`setenv LDFLAGS "-L/usr/local/openmpi4/lib -L/usr/local/lib -L/usr/lib -L/opt/local/lib"`<br />
`setenv LIBS "-lmpi"`<br />
`setenv CPPFLAGS "-I/usr/local/openmpi4/include -I/usr/include”`<br />

The system path should include macports path /opt/local/bin and /opt/local/sbin as well as paths to the OpenMPI binaries and the gfortran binaries. 
<br />

To build COGENT: <br />
1. in the file Make.defs.OSX_HSierra_OMPI, which can be found in Chombo/lib/mk/local, modify MCP_DIR, Z_DIR and HDF5_DIR  if needed to point to your openmpi, lib and hdf5 directories.  Copy as Make.defs.local in Chombo/lib/mk . <br />
2. Modify COGENT/hypre-2.9.0b/doconfig-Darwin-gfortran-opt so that mpi_include points to the OpenMPI include directory and so that /usr/bin in the configure line is replaced by the path to the OpenMPI binaries. Configure by running the modified doconfig, then build/install by running deinstall. <br />
3.  cd to COGENT/exec, then build by running `make all -j 4 MPI=TRUE OPT=TRUE DEBUG=FALSE`. <br />

</ol>
</ol>
