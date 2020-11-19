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

In the download 

```
pwd
```