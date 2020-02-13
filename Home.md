# Welcome to the NCEPLIBS-external wiki!

**This repository and wiki are rapidly changing and not ready for general community use.**

This wiki includes an overview describing how the software in NCEPLIBS-external and an associated repository, NCEPLIBS, satisfies the library dependencies for the [UFS Weather Model](https://github.com/ufs-community/ufs-weather-model/wiki) and the [UFS Medium-Range Weather Application](https://github.com/ufs-community/ufs-mrweather-app/wiki).

For information specific to NCEPLIBS-external, see [Building NCEPLIBS-external](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Building-NCEPLIBS-external) on the navigation bar at right. 

**NOTE: The libraries in NCEPLIBS-external must be built _before_ the libraries in NCEPLIBS.**
## Which Platforms and Compilers are Supported?

[See this link for an explanation of which platforms and compilers are supported](https://github.com/ufs-community/ufs/wiki/Supported-Platforms-and-Compilers).

## Documentation and User Support

The documentation for NCEPLIBS-external is on this wiki - there is not currently a User's Guide. Documentation on building an additional set of required libraries is on the [NCEPLIBS wiki](https://github.com/NOAA-EMC/NCEPLIBS/wiki).

The top-level [README.md](https://github.com/NOAA-EMC/NCEPLIBS-external/) in the NCEPLIBS-external repository includes information about specific versions of system software needed to build the NCEPLIBS-external libraries. It also includes which specific versions of the third-party libraries are needed for tags of NCEPLIBS-external itself. TODO: PLEASE CONFIRM THIS WILL BE TRUE.

You can also get expert help through a user support forum set up specifically for issues related to build dependencies.

<a href="https://forums.ufscommunity.org/forum/build-dependencies"><img width="700" alt="image_2002_build_support_forum" src="https://user-images.githubusercontent.com/3519281/74349693-d5183c80-4d71-11ea-9ecf-60baa485eac4.png"></a>

## Overview of NCEPLIBS and NCEPLIBS-external ##

NCEPLIBS-external and [NCEPLIBS](https://github.com/NOAA-EMC/NCEPLIBS/wiki) contain all the libraries required to build the [UFS Weather Model](https://github.com/ufs-community/ufs-weather-model/wiki) and the [UFS Medium-Range Weather Application](https://github.com/ufs-community/ufs-mrweather-app/wiki). The repositories also include scripts that will help you build those libraries. 

There are two categories of libraries that are needed:
1. Bundled libraries (NCEPLIBS). These are libraries developed for use with the UFS Weather Model. Most have a NCEPLIBS prefix in the repository, e.g. NCEPLIBS-bacio. UFS-UTILS is also included in this category. [See the list of required bundled libraries.](https://github.com/NOAA-EMC/NCEPLIBS/wiki/Bundled-Libraries)
2. Third-party libraries (NCEPLIBS-external). These are libraries that were developed external to the UFS Weather Model. They are general software packages that are also used by other models in the community. Building these is optional, since existing builds of these libraries can be pointed to instead. [See the list of required third-party libraries.](https://github.com/NOAA-EMC/NCEPLIBS/wiki/Third-Party-Libraries)

The NCEPLIBS-external libraries must be built before the NCEPLIBS libraries.

## Preparing to Build

The following sections provide instructions for how to set up systems using macOS or Linux in order to compile NCEPLIBS-external, NCEPLIBS and the UFS applications that require those libraries.

Definitions of the different support levels (e.g. pre-configured, configurable) are on the [Supported Platforms and Compilers](https://github.com/ufs-community/ufs/wiki/Supported-Platforms-and-Compilers) page.

### Setup instructions for configurable systems

Configurable systems are macOS and Linux using the open-source GNU compilers (or a combination of the LLVM clang and GNU gfortran compiler for macOS), and the Intel compilers. Instructions are provided for selected versions of macOS and several Linux distributions/versions. As OS, compiler and library versions evolve over time, the instructions may not reflect the latest versions at all time. They should, however, work if the versions do not differ significantly.

Note that Windows systems and other compilers (e.g. PGI) are not supported at this time.

- Setup instructions for [macOS using gcc and gfortran](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Setup-instructions-for-macOS-Mojave-Catalina-using-gcc-and-gfortran)
- Setup instructions for [macOS using clang and gfortran](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Setup-instructions-for-macOS-Mojave-Catalina-using-clang-and-gfortran)
- Setup instructions for [Red Hat using gcc and gfortran](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Setup-instructions-for-Red-Hat-8-using-gcc-and-gfortran)

### Setup instructions for pre-configured systems

Pre-configured systems do have existing installations of NCEPLIBS-external and NCEPLIBS. Users should not have to build any of these unless new versions of the external libraries or the NCEPLIBS are to be tested. In this case, the following instructions will be useful to repeat the steps the UFS developers have taken. They can also be useful for users trying to install NCEPLIBS-external and NCEPLIBS on other HPC platforms with preinstalled MPI, netCDF, ...

- Installation notes for [NOAA RDHPC Hera using icc and ifort](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Installation-notes-for-NOAA-RDHPC-Hera-using-icc-and-ifort)
- Installation notes for [NOAA RDHPC Jet using icc and ifort](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Installation-notes-for-NOAA-RDHPC-Jet-using-icc-and-ifort)
- Installation notes for [NOAA RDHPC Gaea using icc and ifort](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Installation-notes-for-NOAA-RDHPC-Gaea-using-icc-and-ifort)
- Installation notes for [CISL Cheyenne using icc and ifort](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Installation-notes-for-CISL-Cheyenne-using-icc-and-ifort)
- Installation notes for [CISL Cheyenne using gcc and gfortran](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Installation-notes-for-CISL-Cheyenne-using-gcc-and-gfortran)

