# Step 1: directory structure
First, check to see if the data you need is already downloaded by looking in `/projects/HAQ_LAB/data/WRF_inputs/NARR/<YEAR>`, where `<YEAR>` is the year you want to run. Consider that you'll want to download 12 days prior to your first model day for spin-up (e.g., for model runs beginning Jan. 1, download from Dec. 20 the previous year).

If data for the year you want to run has not yet been downloaded, create the appropriate `<YEAR>` directory: 
```
mkdir /projects/HAQ_LAB/data/WRF_inputs/NARR/<YEAR>
```

# Step 2: download data
Over America, we'll use [NARR data](https://rda.ucar.edu/datasets/ds608.0/). It's available from 1979-present every three hours in GRIB1 format. Here are the steps to download data:
1. Get account with UCAR; register on their website and they’ll email you a password
2. Select data from the website
    1. Click `Data Access >> Web File Listing for regrouped 3-hourly files >> Complete File List`
    2. Select appropriate Group ID
    3. Select files you need
    4. At the top of the page, select `Csh Download Script`, and save the script on ARGO to `/projects/HAQ_LAB/WRF_inputs/NARR/<YEAR>`
    5. Rename the script and change permissions so it can be run: 
    ```
    mv old_file_name.csh getNARRYYYYMM.csh
    chmod 755 getNARRYYYYMM.csh
    ```
3. Download the data by navigating to the `<YEAR>` directory and running `./getNARRYYYYMM.csh YourPassword`, where `YourPassword` corresponds to your UCAR password.
4. Untar the data using the `organize_NARR_tar.sh` script from this repository. 
    1. Save the file to your <YEAR> directory (`/projects/HAQ_LAB/data/WRF_inputs/NARR/<YEAR>`) 
    2. Edit the `work_dir` in the script to match <YEAR> directory
    3. Define a WRF run directory (`wrf_dir`) where you'll run WPS and WRF
    3. Run using `./organize_NARR_tar.sh`
You should end up with seasonal directories full of the untarred raw files in your `wrf_dir`.

Or just tape "for i in *.tar; do tar -xvf $i ; done" in terminal
