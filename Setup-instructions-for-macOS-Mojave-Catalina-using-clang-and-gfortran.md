### macOS Mojave or Catalina using clang-9.0.0 + gfortran-9.2.0

The following instructions were tested on a clean macOS systems (Mojave 1.14.6 and Catalina 10.15.2). Homebrew is used to install the LLVM (clang+clang++) and GNU (gcc+gfortran) compilers. Note that the `export` statements are required for the subsequent steps, as well as for building NCEPLIBS-external, NCEPLIBS and UFS applications.

**Install homebrew, the LLVM/GNU compilers and other utilities**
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

(4) Install clang-9.0.0/clang++-9.0.0

brew install llvm@9

export CC=clang-9
export FC=gfortran-9
export CXX=clang++-9

(5) Install wget-0.20.1

brew install wget

(6) Install cmake-3.16.2

brew install cmake

(7) Install coreutils-8.31 (required later for running the UFS models)
brew install coreutils
```
**Install missing external libraries from NCEPLIBS-external**

The user is referred to [this page](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Building-NCEPLIBS-external) for more detailed instructions on how to build NCEPLIBS-external and configure it (e.g., how to turn off building certain packages such as MPI etc). The default configuration assumes that all dependencies are built and installed: MPI, netCDF, ...
```
cd /usr/local/ufs-release-v1/src
git clone -b ufs-v1.0.0.beta01 --recursive https://github.com/NOAA-EMC/NCEPLIBS-external
cd NCEPLIBS-external
mkdir build && cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr/local/ufs-release-v1 .. 2>&1 | tee log.cmake
make -j8 2>&1 | tee log.make
# no make install needed
```
**Install NCEPLIBS**

The user is referred to the top-level [README.md](https://github.com/NOAA-EMC/NCEPLIBS/) of the NCEPLIBS GitHub repository **THIS DOES NOT YET EXIST!** for more detailed instructions on how to configure and build NCEPLIBS. The default configuration assumes that all dependencies were built by NCEPLIBS-external as described above.
```
cd /usr/local/ufs-release-v1/src
git clone -b ufs-v1.0.0.beta01 --recursive https://github.com/NOAA-EMC/NCEPLIBS
cd NCEPLIBS
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr/local/ufs-release-v1 -DEXTERNAL_LIBS_DIR=/usr/local/ufs-release-v1 .. 2>&1 | tee log.cmake
make -j8 2>&1 | tee log.make
make install 2>&1 | tee log.install
```
To build the UFS models, source the shell script created by the NCEPLIBS installation and adjust the stacksize:
```
ulimit -S -s unlimited
. /usr/local/ufs-release-v1/bin/setenv_nceplibs.sh
```
**Note.** OpenMP support is currently broken with the clang compiler. The UFS models should detect that the clang compiler is used and turn off threading when building the model.