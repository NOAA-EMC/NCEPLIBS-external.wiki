# Welcome to the NCEPLIBS-external wiki!

Please see the top-level [README.md](https://github.com/NOAA-EMC/NCEPLIBS-external) for a general overview. The following sections provide instructions for how to set up systems using macOS or Linux in order to compile NCEPLIBS-external, NCEPLIBS and the UFS applications that require those libraries.

Last update: will be set later when work on this wiki has settled down

## Warning

This documentation as well as the libraries are work in progress and currently undergoing rapid development. Do not expect any of this to work.

## Setup instructions for supported systems

Supported systems are macOS and Linux using the open-source GNU compilers (or a combination of the LLVM clang and GNU gfortran compiler for macOS), and the Intel compilers. Instructions are provided for selected versions of macOS and several Linux distributions/versions. As OS, compiler and library versions evolve over time, the instructions may not reflect the latest versions at all time. They should, however, work if the versions do not differ significantly.

Note that Windows systems and other compilers (e.g. PGI) are not supported at this time.

### macOS Mojave or Catalina using gcc-9.2.0 + gfortran-9.2.0

The following instructions were tested on a clean macOS systems (Mojave 1.14.6 and Catalina 10.15.2). Homebrew is used to install the GNU (gcc+gfortran) compilers. The MPI library is compiled manually with these compilers. Note that the `export` statements are required for the subsequent steps, as well as for building NCEPLIBS-external, NCEPLIBS and UFS applications.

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

export PATH=/usr/local/ufs-release-v1/bin:$PATH
### DO WE NEED THIS? TEST WITHOUT export LD_LIBRARY_PATH=/usr/local/ufs-release-v1/lib:$LD_LIBRARY_PATH

(3) Install gcc-9.2.0/gfortran-9.2.0

brew install gcc@9

export CC=gcc-9
export FC=gfortran-9
export CXX=g++-9

(4) Install wget-0.20.1

brew install wget

(5) Install cmake-3.16.2

brew install cmake

(6) Install OpenMPI-4.0.2 jusing the same compilers that will be used for the model and the libraries
cd /usr/local/ufs-release-v1/src
wget https://download.open-mpi.org/release/open-mpi/v4.0/openmpi-4.0.2.tar.gz
tar -xf openmpi-4.0.2.tar.gz
cd openmpi-4.0.2
./configure \
--prefix=/usr/local/ufs-release-v1 2>&1 | tee log.config
make 2>&1 | tee log.make
make check 2>&1 | tee log.check
make install 2>&1 | tee log.install

# THIS DIDN'T WORK:
### This can be simplified:
### brew install --build-from-source openmpi
### Also not working (fails to build)
### brew install --verbose --cc=$CC --build-from-source openmpi
#

(7) Install missing external libraries
cd /usr/local/ufs-release-v1/src
# DH* TEMPORARY FOR DEVELOPMENT/TESTING
# currently this is still the master branch
#git clone --recursive https://github.com/NOAA-EMC/NCEPLIBS-external
git clone -b esmf_make_remove_curl_add_wgrib2 --recursive https://github.com/climbfuji/NCEPLIBS-external-1
# *DH
cd NCEPLIBS-external
mkdir build && cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr/local/ufs-release-v1 .. 2>&1 | tee log.cmake
make -j 8 2>&1 | tee log.make
# no make install needed

(8) NCEPLIBS
cd /usr/local/ufs-release-v1
# DH* TEMPORARY FOR DEVELOPMENT/TESTING
#git clone -b release/public-v1 --recursive https://github.com/NOAA-EMC/NCEPLIBS
git clone -b cmake_create_shell_script --recursive https://github.com/climbfuji/NCEPLIBS-1 NCEPLIBS
cd NCEPLIBS
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr/local/ufs-release-v1 -DEXTERNAL_LIBS_DIR=/usr/local/ufs-release-v1 .. 2>&1 | tee log.cmake
make -j 8 2>&1 | tee log.make
make install 2>&1 | tee log.install
```
