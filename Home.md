# Welcome to the NCEPLIBS-external wiki!

The software in NCEPLIBS-external and an associated repository, NCEPLIBS, satisfies the library dependencies for the [UFS Weather Model](https://github.com/ufs-community/ufs-weather-model/wiki). For an overview of NCEPLIBS and NCEPLIBS-external, see the [NCEPLIBS wiki](https://github.com/NOAA-EMC/NCEPLIBS/wiki).

For information specific to NCEPLIBS-external, see [Building NCEPLIBS-external](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Building-NCEPLIBS-external) on the navigation bar at right. 

The top-level [README.md](https://github.com/NOAA-EMC/NCEPLIBS-external/) in the NCEPLIBS-external repository includes information about specific versions of system software needed to build the NCEPLIBS-external libraries. It also includes which specific versions of the third-party libraries are needed for tags of NCEPLIBS-external itself. TODO: PLEASE CONFIRM THIS WILL BE TRUE. 

The following sections provide instructions for how to set up systems using macOS or Linux in order to compile NCEPLIBS-external, NCEPLIBS and the UFS applications that require those libraries.

Last update: will be set later when work on this wiki has settled down

## Warning

This documentation as well as the libraries are work in progress and currently undergoing rapid development. Do not expect any of this to work.

## Setup instructions for supported systems

Supported systems are macOS and Linux using the open-source GNU compilers (or a combination of the LLVM clang and GNU gfortran compiler for macOS), and the Intel compilers. Instructions are provided for selected versions of macOS and several Linux distributions/versions. As OS, compiler and library versions evolve over time, the instructions may not reflect the latest versions at all time. They should, however, work if the versions do not differ significantly.

Note that Windows systems and other compilers (e.g. PGI) are not supported at this time.

- Setup instructions for [macOS using gcc and gfortran](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Setup-instructions-for-macOS-Mojave-Catalina-using-gcc-and-gfortran)
- Setup instructions for [macOS using clang and gfortran](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Setup-instructions-for-macOS-Mojave-Catalina-using-clang-and-gfortran)
- Setup instructions for [Red Hat using gcc and gfortran](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Setup-instructions-for-Red-Hat-8-using-gcc-and-gfortran)

## Setup instructions for preconfigured systems

Preconfigured systems do have existing installations of NCEPLIBS-external and NCEPLIBS. Users should not have to build any of these unless new versions of the external libraries or the NCEPLIBS are to be tested. In this case, the following instructions will be useful to repeat the steps the UFS developers have taken. They can also be useful for users trying to install NCEPLIBS-external and NCEPLIBS on other HPC platforms with preinstalled MPI, netCDF, ...

- Installation notes for [NOAA RDHPC Hera using icc and ifort](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Installation-notes-for-NOAA-RDHPC-Hera-using-icc-and-ifort)
- Installation notes for [NOAA RDHPC Jet using icc and ifort](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Installation-notes-for-NOAA-RDHPC-Jet-using-icc-and-ifort)
- Installation notes for [NOAA RDHPC Gaea using icc and ifort](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Installation-notes-for-NOAA-RDHPC-Gaea-using-icc-and-ifort)
- Installation notes for [CISL Cheyenne using icc and ifort](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Installation-notes-for-CISL-Cheyenne-using-icc-and-ifort)
- Installation notes for [CISL Cheyenne using gcc and gfortran](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Installation-notes-for-CISL-Cheyenne-using-gcc-and-gfortran)