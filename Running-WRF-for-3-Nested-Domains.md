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

For example:
 
        cd WPS-4.2/util and use 
        ./g2print.exe ../../GFS/15June_30July2017/20170615.nam.t06z.awphys00.tm00.grib2 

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


****Metgrid****

Run metgrid.exe to interpolate the input data on our model domain:

         ./metgrid.exe

Look for "Successful completion of metgrid" at the end of the run, indicating that all went well during the execution. This step will create the following files :

<img width="334" alt="Screenshot 2024-05-28 at 2 35 04 PM" src="https://github.com/HAQ-Lab/WRF_on_ARGO/assets/143648093/44fd6f44-c4b9-4b4c-bd51-9704ba8e1ff0">

**Part2: WRF**

1. Ensure you are in the WRF-4.2.1 directory. For this case we are going to run in the run/ directory.

        cd run

2. Edit namelist.input

        &time_control
        run_days                            = 14,
        run_hours                           = 6,
        run_minutes                         = 0,
        run_seconds                         = 0,
        start_year                          = 2017, 2017, 2017,
        start_month                         = 07,   07,   07,
        start_day                           = 13,   13,   13,
        start_hour                          = 00,   00,   00,
        end_year                            = 2017, 2017, 2017,
        end_month                           = 07,   07,   07,
        end_day                             = 14,   14,   14,
        end_hour                            = 18,   18,   18,
        interval_seconds                    = 21600
        input_from_file                     = .true.,.true.,.true.,
        history_interval                    = 60,  60,   60,
        frames_per_outfile                  = 24, 24, 24,
        restart                             = .false.,
        restart_interval                    = 1440,
        io_form_history                     = 2
        io_form_restart                     = 2
        io_form_input                       = 2
        io_form_boundary                    = 2
        /
        
        &domains
        time_step                           = 60,
        time_step_fract_num                 = 0,
        time_step_fract_den                 = 1,
        max_dom                             = 3,
        e_we                                = 472,    301,   77,
        e_sn                                = 312,    301,   77,
        e_vert                              = 35,    35,    35,
        p_top_requested                     = 5000,
        num_metgrid_levels                  = 40,
        num_metgrid_soil_levels             = 4,
        dx                                  = 12000,
        dy                                  = 12000,
        grid_id                             = 1,     2,     3,
        parent_id                           = 1,     1,     2,
        i_parent_start                      = 1,     300,    177,
        j_parent_start                      = 1,     120,    100,
        parent_grid_ratio                   = 1,     3,     4,
        parent_time_step_ratio              = 1,     3,     3,
        feedback                            = 1,
        smooth_option                       = 2,
        smooth_cg_topo                      = .true.,
        /

       &physics
       physics_suite                       = 'CONUS'
       mp_physics                          = 3,    3,    3,
       cu_physics                          = 1,    1,    1,
       ra_lw_physics                       = 1,    1,    1,
       ra_sw_physics                       = 1,    1,    1,
       bl_pbl_physics                      = 1,    1,    1,
       sf_sfclay_physics                   = 1,    1,    1,
       sf_surface_physics                  = 1,    1,    1,
       radt                                = 12,   12,   12,
       bldt                                = 0,     0,     0,
       cudt                                = 5,     5,     5,
       icloud                              = 1,
       num_land_cat                        = 21,
       sf_urban_physics                    = 0,     0,     0,
       /
       
       &fdda
       /
              
       &dynamics
       hybrid_opt                          = 2, 
       w_damping                           = 1,
       diff_opt                            = 1,      1,      1,
       km_opt                              = 4,      4,      4,
       diff_6th_opt                        = 0,      0,      0,
       diff_6th_factor                     = 0.12,   0.12,   0.12,
       base_temp                           = 290.
       damp_opt                            = 3,
       zdamp                               = 5000.,  5000.,  5000.,
       dampcoef                            = 0.2,    0.2,    0.2
       khdif                               = 0,      0,      0,
       kvdif                               = 0,      0,      0,
       non_hydrostatic                     = .true., .true., .true.,
       moist_adv_opt                       = 1,      1,      1,     
       scalar_adv_opt                      = 1,      1,      1,     
       gwd_opt                             = 0,
       /
        
       &bdy_control
       spec_bdy_width                      = 5,
       specified                           = .true.
       /
       
       &grib2
       /
        
       &namelist_quilt
       nio_tasks_per_group = 0,
       nio_groups = 1,
       /

For explanation of terms look [here.](https://www2.mmm.ucar.edu/wrf/users/namelist_best_prac_wrf.html)

3. Link in the met_em files created with metgrid.exe

       ln -sf ../../../WPS/met_em.d0* .2017-07* . 

4. Run real.exe and check that the program ran correctly.
    
Note: This will overwrite wrfinput_d01 and wrfbdy_d01 files you may have from previous runs,
    
so save your old files somewhere else if you would like to keep them.
    
Check that the following three files have been created which will clearly specify the error, or say “SUCCESS COMPLETE REAL_EM INIT” if there are no errors.

      wrfbdy_d01
      wrfinput_d01
      wrfinput_d02
      wrfinput_d03

5. Run wrf.exe

As this step may take a longer time to compelete, it is better to submit WRF run using slurm, for this purpose we need to write a script like below:

    #!/bin/bash -f
    
    #SBATCH --job-name=12km_3nesting_time-step-ratio
    #SBATCH --constraint=amd
    #SBATCH --partition=bigmem
    ##SBATCH --partition=normal
    #SBATCH --time=5-00:00:00
    #SBATCH --ntasks=64
    #SBATCH --nodes=1
    ##SBATCH --tasks-per-node=32   #new
    #SBATCH --mem-per-cpu=20G
    ##SBATCH --mem=500G
    ##SBATCH --mem=1000G
    #SBATCH --mail-user=hhallaji@gmu.edu    #Email account
    #SBATCH --mail-type=FAIL,BEGIN,END           #When to email
    #SBATCH --output=/scratch/%u/logs/%x-%j.out  # Output file
    #SBATCH --error=/scratch/%u/logs/%x-%j.err   # Error file
    ##SBATCH --nodelist=amd[081-082]
    
    #load modules 
    export LD_LIBRARY_PATH=/projects/HAQ_LAB/hhallaji/wrf/WRF/libs/netcdf/lib:$LD_LIBRARY_PATH
    #module load hdf5/1.12.0-a7

    cd /projects/HAQ_LAB/hhallaji/wrf/WRF/WRF-4.2.1/run-6

    mpirun -n 64 ./wrf.exe

Check that the following files have been created:

    wrfout_d01_2017-07-01_00:00:00
    wrfout_d02_2017-07-01_00:00:00
    wrfout_d03_2017-07-01_00:00:00

* Restart Run 

A restart run allows a user to extend a run to a longer simulation period. It is effectively a continuous run made of several shorter 

runs. Hence the results at the end of one or more restart runs should be identical to a single run without any restart.

In order to do a restart run, one must first create a restart file. This is done by setting the namelist variable restart_interval 

(default unit is in minutes) to be equal to or less than the simulation length in the first model run, as specified by run_* variables or 

start_* and end_* times. When the model reaches the time to write a restart file, a restart file named wrfrst_d<domain>_<date> will be 

written. The date string represents the time when the restart file is valid.  When one starts the restart run, edit the namelist.input 

file, so that your start_* time will be set to the restart time (which is the time the restart file is written). The other namelist 

variable one must set is restart, this variable should be set to .true. for a restart run. In summary, these namelist entries should be 

modified: start_*, end_*:  restart:    start and end times for restart model integration logical to indicate whether the run is a restart 

or not If the history and restart intervals are changed in a restart run, and the outcome isn’t what is expected to be, use namelist 

‘override_restart_timers = .true.’. If history output is desired at the time of restart, use namelist ‘write_hist_at_0h_rst = .true.’  

      








