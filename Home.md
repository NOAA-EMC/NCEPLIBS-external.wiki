# Welcome to the NCEPLIBS-external wiki!

NCEPLIBS-external and [NCEPLIBS](https://github.com/NOAA-EMC/NCEPLIBS/wiki) contain all the libraries required to build the [UFS Weather Model](https://github.com/ufs-community/ufs-weather-model/wiki) and the [UFS Medium-Range Weather Application](https://github.com/ufs-community/ufs-mrweather-app/wiki). The repositories also include scripts that will help you build those libraries. 

There are two categories of libraries that are needed:
1. Bundled libraries (NCEPLIBS). These are libraries developed for use with the UFS Weather Model. Most have a NCEPLIBS prefix in the repository, e.g. NCEPLIBS-bacio. Select tools from the UFS Utilities repository (UFS-UTILS) are also included in this category. 
2. Third-party libraries (NCEPLIBS-external). These are libraries that were developed external to the UFS Weather Model. They are general software packages that are also used by other models in the community. Building these is optional, since existing builds of these libraries can be pointed to instead. 

**NOTE: The libraries in NCEPLIBS-external must be built _before_ the libraries in NCEPLIBS.**

## Documentation and User Support

[See this link for an explanation of which platforms and compilers are supported](https://github.com/ufs-community/ufs/wiki/Supported-Platforms-and-Compilers). This will help to determine if you need to build NCEPLIBS and NCEPLIBS-external or are working on a system that is already preconfigured. On preconfigured platforms, the libraries are already available. Note also that on preconfigured platforms, use of the CIME workflow for the Medium-Range Weather Application means that you do not have to load modules or set environment variables for NCEPLIBS-external or NCEPLIBS.

Detailed documentation on building NCEPLIBS-external, NCEPLIBS, _and_ the UFS Weather Model is in the [`doc/README_*.txt`](https://github.com/NOAA-EMC/NCEPLIBS-external/tree/master/doc) files of this repository. If you are planning to build the UFS Medium-Range Weather Application, you do not need to follow the instructions in those files for building the Weather Model - the Application will build the model for you. 

It is a good idea to check them as a first step, to see if your system or one similar to it is included. At the end of each of the [`doc/README_*.txt` files](https://github.com/NOAA-EMC/NCEPLIBS-external/tree/master/doc), information is also provided on how to load the libraries on preconfigured platforms or set the required variables on other platforms. They may be all the documentation you need. Be sure to use the branch or tag that corresponds to the version of the application or model code that you are using, and be sure your WORK directory path is defined.

If your platform is not included in the platform- and compiler-specific README files, there is a more generic set of instructions in the top-level [README.md](https://github.com/NOAA-EMC/NCEPLIBS-external/) of this repository, and in the top level [README.md](https://github.com/NOAA-EMC/NCEPLIBS/tree/release/public-v1) of the NCEPLIBS repository. It may still be a good idea to look at some of the platform- and compiler-specific READMEs as a guide. Again, be sure to use the branch or tag that corresponds to the version of the code that you are using.

The top-level README in this repository includes a troubleshooting section that may be helpful.

You can also get expert help through a user support forum set up specifically for issues related to build dependencies.

<a href="https://forums.ufscommunity.org/forum/build-dependencies"><img width="700" alt="image_2002_build_support_forum" src="https://user-images.githubusercontent.com/3519281/74349693-d5183c80-4d71-11ea-9ecf-60baa485eac4.png"></a>








