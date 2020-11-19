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
## Downloading meteorology data
Over America, we'll use NARR data: https://rda.ucar.edu/datasets/ds608.0/

copy the directory structure for WRF data using rsync: `rsync -a --include '*/' --exclude '*' \projects\HAQ_LAB\WRF_inputs/NARR/2017 \projects\HAQ_LAB\WRF_inputs/NARR/YEAR`

●	Get account with ucar; register on their website and they’ll email you a password.
●	Select data from website:

(i) Select Web File Listing for regrouped 3-hourly files








(ii) Select Complete File List












(iii) Select 3HRLY.2008 in Group ID





























(iv) Select all files




















(v) Select Csh Download Script





















b) Copy csh script to directory, and rename it getnarrYYYY.csh. Give the file appropriate permissions: chmod 755 getnarrYYYY.csh

●	For this, you need the private module including your personal NCAR passwd.  First copy Sunni’s NCAR pass module to your account and then modify the password in the file
> cp  /nv/hska1/civey3/privatemodules/NCARpass  ~/privatemodules

●	Modify pbs script to execute csh on PACE, and rename it downldNARRYY.pbs.  Submit pbs to queue: msub downldNARRYY.pbs.  Check status with qstat or qstat -n

c) Untar data using tarxvf.csh (means extraction, verbose, folders) gives bunch of hourly files such as merged_AWIP32.YYYYMMDDHH.3D.  The untar process takes several hours to complete.

d) Copy the NARRFix file from Sunni’s directory to your own NARR subdirectory:
/nv/hska1/civey3/scratch/WRFV3/WPS/WPS_Inputs/NARR/2005raw/NARRFIX:1979-11-08_00

e) merged_* files are broken into seasons in ../WPS_Inputs/NARR/2007raw
> mkdir run_wint && cd run_wint && mkdir MERGE && cd ..
> mkdir run_spri && cd run_spri && mkdir MERGE && cd ..
> mkdir run_summ && cd run_summ && mkdir MERGE && cd ..
> mkdir run_fall && cd run_fall && mkdir MERGE && cd ..

> mv merged*200701* run_wint/MERGE
> mv merged*200702* run_wint/MERGE
> mv merged*200703* run_wint/MERGE
Move 04, 05, 06 to  run_spri/MERGE;  move 07, 08, 09 to run_summ/MERGE; and move 10, 11, 12 to run_fall/MERGE

CAUTION: we keep all the tar files in ../WPS_Inputs/NARR/2007raw

> cp NARRFIX:1979-11-08_00 run_wint/MERGE
> cp NARRFIX:1979-11-08_00 run_spri/MERGE
> cp NARRFIX:1979-11-08_00 run_summ/MERGE
> cp NARRFIX:1979-11-08_00 run_fall/MERGE
