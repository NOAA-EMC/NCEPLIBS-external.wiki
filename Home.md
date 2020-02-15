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


