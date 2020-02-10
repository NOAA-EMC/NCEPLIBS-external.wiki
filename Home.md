# Welcome to the NCEPLIBS-external wiki!

Please see the top-level [README.md](https://github.com/NOAA-EMC/NCEPLIBS-external/) for a general overview. The following sections provide instructions for how to set up systems using macOS or Linux in order to compile NCEPLIBS-external, NCEPLIBS and the UFS applications that require those libraries.

Last update: will be set later when work on this wiki has settled down

## Warning

This documentation as well as the libraries are work in progress and currently undergoing rapid development. Do not expect any of this to work.

## Setup instructions for supported systems

Supported systems are macOS and Linux using the open-source GNU compilers (or a combination of the LLVM clang and GNU gfortran compiler for macOS), and the Intel compilers. Instructions are provided for selected versions of macOS and several Linux distributions/versions. As OS, compiler and library versions evolve over time, the instructions may not reflect the latest versions at all time. They should, however, work if the versions do not differ significantly.

Note that Windows systems and other compilers (e.g. PGI) are not supported at this time.

- Setup instructions for [macOS using gcc and gfortran](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Setup-instructions-for-macOS-using-gcc-and-gfortran)

- Setup instructions for [Red Hat gcc-8.3.1 gfortran](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki/Setup-instructions-for-redhat-using-gcc-and-gfortran)

### Red Hat Enterprise Linux 8.1 using gcc-8.3.1 and gfortran-8.3.1

The following steps were tested on a Red Hat 8 Amazon EC2 compute node, which comes with essentially no packages installed. Many of the packages that are installed with yum in the following may already be installed on your system. Note that the `yum` Open MPI library did not work correctly in our tests, instead the NCEPLIBS-external MPICH version is used.

A t3a.2xlarge instance with 16 cores and 32GB of memory was used, although a smaller instance with 16GB of memory and fewer cores should suffice (need to adjust the number of parallel threads for the make calls).

**Install the GNU compilers and other utilities**
```
sudo su
# Optional: this is usually a good idea, but should be used with care (it may destroy your existing setup)
yum update
# Install gcc-8.3.1, g++-8.3.1 and gfortran-8.3.1
yum install -y gcc-gfortran gcc-c++
# Install wget-1.19.5
yum install -y wget
# Install git-2.18.2
yum install -y git
# Install make-4.2.1
yum install -y make
# Install openssl-devel-1.1.1
yum install -y openssl-devel
# Install Python-2.7.16
yum install -y python2
alternatives --config python
# choose /usr/bin/python2
mkdir /usr/local/ufs-release-v1
chown -R ec2-user:ec2-user /usr/local/ufs-release-v1
exit

export CC=gcc
export CXX=g++
export FC=gfortran

cd /usr/local/ufs-release-v1
mkdir src
```
**Install missing external libraries from NCEPLIBS-external**

```
cd /usr/local/ufs-release-v1/src
git clone -b ufs-v1.0.0.alpha01 --recursive https://github.com/NOAA-EMC/NCEPLIBS-external
cd NCEPLIBS-external
# Install cmake 3.16.3 (default OS version is too old)
cd cmake-src
./bootstrap --prefix=/usr/local/ufs-release-v1
make
make install
cd ..
mkdir build && cd build
/usr/local/ufs-release-v1/bin/cmake -DCMAKE_INSTALL_PREFIX=/usr/local/ufs-release-v1 .. 2>&1 | tee log.cmake
make -j16 2>&1 | tee log.make
```

**Install NCEPLIBS**

The user is referred to the top-level [README.md](https://github.com/NOAA-EMC/NCEPLIBS/) of the NCEPLIBS GitHub repository **THIS DOES NOT YET EXIST!** for more detailed instructions on how to configure and build NCEPLIBS. The default configuration assumes that all dependencies were built by NCEPLIBS-external as described above.
```
cd /usr/local/ufs-release-v1/src
git clone -b release/public-v1 --recursive https://github.com/NOAA-EMC/NCEPLIBS
cd NCEPLIBS
# DH* temporary: turn off static linking of gfortran library, broken on Redhat 8
sed -i 's/set(link_flags "-static-libgfortran")/#set(link_flags "-static-libgfortran")/g' NCEPLIBS-grib_util/sorc/copygb2.fd/CMakeLists.txt
# *DH
mkdir build
cd build
/usr/local/ufs-release-v1/bin/cmake -DCMAKE_INSTALL_PREFIX=/usr/local/ufs-release-v1 -DEXTERNAL_LIBS_DIR=/usr/local/ufs-release-v1 .. 2>&1 | tee log.cmake
make -j16 2>&1 | tee log.make
make install 2>&1 | tee log.install
```

Note: in our test of the simple test case of the UFS weather model (https://github.com/ufs-community/ufs-weather-model/wiki/Getting-Started#3-download-a-test-case), it was necessary to set the number of Open MP threads to 1 (see also https://github.com/ufs-community/ufs-weather-model/issues/51) and adjust the stacksize:
```
ulimit -s unlimited
OMP_NUM_THREADS=1 time mpiexec -n 8 ./ufs_weather_model 2>&1 | tee ufs_weather_model.log
```