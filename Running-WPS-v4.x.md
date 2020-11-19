# start an interactive job
```
srun --mem 15g -t 0-02:00 -c 1 -N 1 --pty /bin/bash
```

# Set environmental variables
You can run the following commands before each run: 
```
$ csh
$ setenv DIR ~/lhennem/Build_WRF/LIBRARIES/
$ setenv NETCDF $DIR/netcdf
```
...or add the following to your `~/.bash_profile`:
```
DIR=~/lhennem/Build_WRF/LIBRARIES
NETCDF=$DIR/netcdf
```
# Edit namelist.wps
To add: information on group grid domains

# Geogrid
Follow steps [here](https://www2.mmm.ucar.edu/wrf/OnLineTutorial/Basics/GEOGRID/index.php)

## View grid domain
This doesn't work for me.
```
ncl util/plotgrids.ncl
```

# Ungrib
[Download the meteorological data.](https://github.com/HAQ-Lab/WRF_on_ARGO/wiki/Download-and-organize-NARR-data)

In the download process, you will create a WRF run directory that houses the untarred `merged_...` files in 4 seasonal directories (wint, spri, summ, and wint). You'll need to run ungrib in each directory.
1. Navigate to your WRF run directory that houses the 4 seasonal directories
2. Link in the group ungrib.exe executable:
```
ln -s /projects/HAQ_LAB/lhennem/Build_WRF/WPS/ungrib.exe ungrib.exe
```
3. Link the Vtable:
```
mkdir ungrib
cd ungrib
mkdir Variable_Tables
cd Variable_Tables
ln -sf /projects/HAQ_LAB/lhennem/Build_WRF/WPS/ungrib/Variable_Tables/Vtable.NARR Vtable
```
