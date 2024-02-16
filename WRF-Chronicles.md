**Part1: WPS**

<img width="758" alt="Screenshot 2024-02-12 at 4 06 47 PM" src="https://github.com/HAQ-Lab/WRF_on_ARGO/assets/143648093/e8e90cf8-85d8-4e9b-b02c-2fdae8acaa2c">


The WRF Preprocessing System operates through three fundamental stages:

1) Establish a broad model domain and any included nested domains using geogrid.exe.
2) Retrieve meteorological fields from GRIB data sets for the designated simulation period through ungrib.exe.
3) Perform horizontal interpolation of meteorological fields onto the model domains with metgrid.exe.

It's worth noting that I've mentioned the ungrib.exe process initially, followed by geogrid.exe. However, these processes can be executed concurrently, and their sequence is not critical.

**** Ungrib****

The purpose of UNGRIB is to unpack GRIB (GRIB1 and GRIB2) meteorological data and pack it into an [intermediate file format](https://www2.mmm.ucar.edu/wrf/OnLineTutorial/IM_files/index.php).

It is worth knowing that UNGRIB
   - is NOT dependent on any WRF model domain.
   - is NOT dependent on GEOGRID.
   - does NOT cut down the data according to your model domain specification. It simply unpacks the required fields and writes them out into a format that the METGRID program can read.


**1) Downloading GFS data**

For last 10 days, [it](https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/) is a good source.

For archived data: For USA, [NCEP North American Mesoscale (NAM)](https://rda.ucar.edu/datasets/ds609.0/) with 12 km 6 hourly outputs (Vtable: Vtable.NAM) might be better.

Downloading the files:

select your data

use csh download script option and download the generated file 
    

Make the file executable using chmod -x <name_of_script>.sh

Note that this is a .csh script so run it using ./<name_of_script>.sh


2) [Familiarize yourself with the data](https://www2.mmm.ucar.edu/wrf/OnLineTutorial/Basics/UNGRIB/data_fam.php)

3) Link the correct Vtable

         ln -sf ungrib/Variable_Tables/Vtable.NAM Vtable

*See sample Vtables in the WPS/ungrib/Variable_Tables/ directory to specify which fields to unpack from the GRIB files. The Vtables list the fields and their GRIB codes that must be unpacked from the GRIB files.

4) Link the input GRIB data

         ./link_grib.csh path_to_data
         ls
Now you will see files like GRIBFILE.AAA GRIBFILE.AAB GRIBFILE.AAC.


5) Edit the &share and &ungrib sections of the namelist.wps file. You only need to pay attention to the following parameters:

    start_date ; end_date ; interval_seconds ; prefix

6) Run ungrib.exe

        ./ungrib.exe
        ls
7) Familiarize yourself with the [intermediate files](https://www2.mmm.ucar.edu/wrf/OnLineTutorial/Basics/UNGRIB/data_fam_IM.php)

****Geogrid****

Before running geogreid.exe, we should download geographic data which has been completely explained [here](https://github.com/HAQ-Lab/WRF_on_ARGO/wiki/wrf_4.2.1_installation) at Running WRF using GFS dataset part.

1) Setup the Model domains

Also we need to change the variables in namelist.wps based on the needed setting. 

Ensure you are in the WPS/ directory (for me it is: /projects/HAQ_LAB/hhallaji/wrf/WRF/WPS4-2/)

For explanation of terms look [here](https://www2.mmm.ucar.edu/wrf/users/docs/user_guide_V3/user_guide_V3.9/contents.html).

The two_way nested run, with two input files is recommended.

Then I changed these variables for my case:

              &share
              wrf_core = 'ARW',
              max_dom = 3,
              start_date = '2017-07-01_00:00:00','2017-07-01_00:00:00','2017-07-01_00:00:00',
              end_date   = '2017-07-14_18:00:00','2017-07-14_18:00:00','2017-07-01_00:00:00',
              interval_seconds = 21600
              io_form_geogrid = 2,
              /

              &geogrid
              parent_id         =   1,   1,  2,
              parent_grid_ratio =   1,   3,  3,
              i_parent_start    =   1,  300, 177,
              j_parent_start    =   1,  120, 100,
              e_we              =  472, 301, 79,
              e_sn              =  312, 301, 79,
              !
              !!!!!!!!!!!!!!!!!!!!!!!!!!!! IMPORTANT NOTE !!!!!!!!!!!!!!!!!!!!!!!!!!!!
              ! The default datasets used to produce the MAXSNOALB and ALBEDO12M
              ! fields have changed in WPS v4.0. These fields are now interpolated
              ! from MODIS-based datasets.
              !
              ! To match the output given by the default namelist.wps in WPS v3.9.1,
              ! the following setting for geog_data_res may be used:
              !
              ! geog_data_res = 'maxsnowalb_ncep+albedo_ncep+default', 'maxsnowalb_ncep+albedo_ncep+default', 
              !
              !!!!!!!!!!!!!!!!!!!!!!!!!!!! IMPORTANT NOTE !!!!!!!!!!!!!!!!!!!!!!!!!!!!
              !
              geog_data_res = 'default', 'default', 'default',
              dx = 12000,
              dy = 12000,
              map_proj = 'lambert',
              ref_lat   =  40.0,
              ref_lon   =  -97.00,
              ref_x     =  219.5,
              ref_y     = 150.5,
              truelat1  = 33.0,
              truelat2  = 45.0,
              stand_lon = -97.0,
              geog_data_path = '/projects/HAQ_LAB/hhallaji/wrf/WRF/geog'
              /

             &ungrib
             out_format = 'WPS',
             prefix = 'grib2',
             /

            &metgrid
            fg_name = 'grib2'
            io_form_metgrid = 2, 
            /

Before running geogrid.exe, let's make sure the domain is in the right location.
           
           ncl util/plotgrids.ncl

Now run geogrid.exe to create static data for this domain:

          ./geogrid.exe
          ls

There will 3 files named geo_em.d01.nc, geo_em.d02.nc and geo_em.d03.nc

Check the contents of these files:

          ncview geo_em.d01.nc






