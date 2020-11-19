Here, we describe the process for installing WRF on Argo. This is an adapted version of the tutorial [here.](https://www2.mmm.ucar.edu/wrf/OnLineTutorial/)

*NEED: documentation of all compilers and versions used---to be placed in README in the build directory*

# Downloading source code
Go to the [download site](https://www2.mmm.ucar.edu/wrf/users/download/get_sources_new.php) and register if necessary. Into a directory named Build_WRF, execute the two `git clone` commands documented on that page. This will create two directories---WRF and WPS.

# set environmental variables
```
$ csh
$ setenv DIR ~/lhennem/Build_WRF/LIBRARIES/
$ setenv CC gcc
$ setenv CXX g++
$ setenv FC gfortran
$ setenv FCFLAGS -m64
$ setenv F77 gfortran
$ setenv FFLAGS -m64
$ setenv JASPERLIB $DIR/grib2/lib
$ setenv JASPERINC $DIR/grib2/include
$ setenv LDFLAGS -L$DIR/grib2/lib
$ setenv CPPFLAGS -I$DIR/grib2/include
$ setenv NETCDF $DIR/netcdf
$ setenv PATH $DIR/netcdf/bin:$PATH
$ setenv PATH $DIR/mpich/bin:$PATH

```

# Building libraries
To install the necessary libraries, follow the instructions [here](https://www2.mmm.ucar.edu/wrf/OnLineTutorial/compilation_tutorial.php)

# Building WRF
Which configure option did we use? (34)
Which selection to compile for nesting? (1)
Modules to load-- intel?

# Building WPS
Configure option: 1.  Linux x86_64, gfortran    (serial)

Once built, copy the `namelist.wps` file to save the original.
```
$ cp namelist.wps namelist.wps_orig
```

# Static Geography Data
Download into your Build_WRF directory using:
```
wget https://www2.mmm.ucar.edu/wrf/src/wps_files/geog_high_res_mandatory.tar.gz
```

# Questions
What about compressed NETCDF format?