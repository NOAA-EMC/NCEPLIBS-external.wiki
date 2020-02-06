# Welcome to the NCEPLIBS-external wiki!

Please see the top-level [README.md](https://github.com/NOAA-EMC/NCEPLIBS-external/) for a general overview. The following sections provide instructions for how to set up systems using macOS or Linux in order to compile NCEPLIBS-external, NCEPLIBS and the UFS applications that require those libraries.

Last update: will be set later when work on this wiki has settled down

## Warning

This documentation as well as the libraries are work in progress and currently undergoing rapid development. Do not expect any of this to work.

## Setup instructions for supported systems

Supported systems are macOS and Linux using the open-source GNU compilers (or a combination of the LLVM clang and GNU gfortran compiler for macOS), and the Intel compilers. Instructions are provided for selected versions of macOS and several Linux distributions/versions. As OS, compiler and library versions evolve over time, the instructions may not reflect the latest versions at all time. They should, however, work if the versions do not differ significantly.

Note that Windows systems and other compilers (e.g. PGI) are not supported at this time.

### macOS Mojave or Catalina using gcc-9.2.0 + gfortran-9.2.0

The following instructions were tested on a clean macOS systems (Mojave 1.14.6 and Catalina 10.15.2). Homebrew is used to install the GNU (gcc+gfortran) compilers. Note that the `export` statements are required for the subsequent steps, as well as for building NCEPLIBS-external, NCEPLIBS and UFS applications.

**Install homebrew, the GNU compilers and other utilities**
```
(1) Install homebrew
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

(1a) Mojave only: Install SDK headers
open /Library/Developer/CommandLineTools/Packages/macOS_SDK_headers_for_macOS_10.14.pkg

(2) Create directories
sudo su
mkdir /usr/local/ufs-release-v1
chown YOUR_USERNAME:YOUR_GROUPNAME /usr/local/ufs-release-v1
exit
cd /usr/local/ufs-release-v1
mkdir src

(3) Install gcc-9.2.0/gfortran-9.2.0

brew install gcc@9

export CC=gcc-9
export FC=gfortran-9
export CXX=g++-9

(4) Install wget-0.20.1

brew install wget

(5) Install cmake-3.16.2

brew install cmake
```
**Install missing external libraries from NCEPLIBS-external**

The user is referred to the top-level [README.md](https://github.com/NOAA-EMC/NCEPLIBS-external/) of this repository for more detailed instructions on how to build NCEPLIBS-external and configure it. The default configuration assumes that all dependencies are built and installed: MPI, netCDF, ...
```
cd /usr/local/ufs-release-v1/src
git clone --recursive https://github.com/NOAA-EMC/NCEPLIBS-external
cd NCEPLIBS-external
mkdir build && cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr/local/ufs-release-v1 .. 2>&1 | tee log.cmake
make -j 8 2>&1 | tee log.make
# no make install needed
```
**Install NCEPLIBS**

The user is referred to the top-level [README.md](https://github.com/NOAA-EMC/NCEPLIBS/) of the NCEPLIBS GitHub repository **THIS DOES NOT YET EXIST!** for more detailed instructions on how to configure and build NCEPLIBS. The default configuration assumes that all dependencies were built by NCEPLIBS-external as described above.
```
cd /usr/local/ufs-release-v1/src
git clone -b release/public-v1 --recursive https://github.com/NOAA-EMC/NCEPLIBS
cd NCEPLIBS
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr/local/ufs-release-v1 -DEXTERNAL_LIBS_DIR=/usr/local/ufs-release-v1 .. 2>&1 | tee log.cmake
make -j 8 2>&1 | tee log.make
make install 2>&1 | tee log.install
```

### Red Hat Enterprise Linux 8.x

WORK IN PROGRESS ... (Dom's task)

