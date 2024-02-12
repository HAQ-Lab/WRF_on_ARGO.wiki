Part1: WPS

<img width="758" alt="Screenshot 2024-02-12 at 4 06 47 PM" src="https://github.com/HAQ-Lab/WRF_on_ARGO/assets/143648093/e8e90cf8-85d8-4e9b-b02c-2fdae8acaa2c">


The WRF Preprocessing System operates through three fundamental stages:

1) Establish a broad model domain and any included nested domains using geogrid.exe.
2) Retrieve meteorological fields from GRIB data sets for the designated simulation period through ungrib.exe.
3) Perform horizontal interpolation of meteorological fields onto the model domains with metgrid.exe.

It's worth noting that I've mentioned the ungrib.exe process initially, followed by geogrid.exe. However, these processes can be executed concurrently, and their sequence is not critical.

Downloading GFS data

For last 10 days, [it](https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/) is a good source.

For archived data: For USA, [NCEP North American Mesoscale (NAM)](https://rda.ucar.edu/datasets/ds609.0/) with 12 km 6 hourly outputs (Vtable: Vtable.NAM) might be better.

Downloading the files:

select your data

use csh download script option and download the generated file 
    

Make the file executable using chmod -x <name_of_script>.sh

Note that this is a .csh script so run it using ./<name_of_script>.sh

Ungrib:

