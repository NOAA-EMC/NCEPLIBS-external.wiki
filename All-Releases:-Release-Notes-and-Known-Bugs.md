# NCEPLIBS-external and NCEPLIBS v1.0

## Tag
ufs-v1.0.0

## Known Bugs

* NCEPLIBS-external and NCEPLIBS: (for both) If cmake finds netcdf and netcdf-fortran, it writes the correct log message to stdout, but later on says “Found NETCDF_LIBRARIES: [empty]“. This can be disregarded as long as cmake said beforehand that it found netcdf and netcdf-fortran.

* Other bugs will be added as they are discovered.