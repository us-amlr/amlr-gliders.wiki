The amlr-gliders repo is structured such that Python functions in the amlrgliders module are called by Python [scripts](https://github.com/us-amlr/amlr-gliders/tree/main/scripts) that can be run from the command line. There are three scripts for three separate steps: 

1) Scraping data from the SFMC, and copying that data (e.g., sbd/tbd/ad2 files) to appropriate places in the relevant glider deployment directory.
2) Using an adapted version of John Kerfoots processDbds.sh script to convert Slocum binary files to Ascii DBA files.
3) Use gdm to parse DBA files and write NetCDF files and AMLR-specific intermediate data products.

This page describes how these scripts can be used to process AMLR glider data in the AMLR GCP project. See the 'Google Cloud - VM' section of the Installation page for how to install amlr-gliders on a GCP VM.

Todo: add test files to the repo to use in these examples.

# Deployment Configuration

To process data and write outputs with appropriate metadata, amlr-gliders requires that each deployment have four yaml metadata files. As described in the [AMLR Glider Directory Structure](https://docs.google.com/document/d/1X5DB4rQRBhBqnFdAAY_5Eyh_yPjG3UZ43Ga7ZGWcSsg/edit?usp=sharing), these files live in 'glider-YYYYmmdd/glider/config/gdm' and must be included in each glider deployment directory. 

Templates for these files (deployment.yml, instruments.yml, sensor_defs.yml, and global_attributes.yml)are in the [amlr-gliders/resources](https://github.com/us-amlr/amlr-gliders/tree/main/resources/config-templates) folder. Note that there are two different global_attributes.yml templates: one for FREEBYRD deployments and one for SANDIEGO deployments. The deployment, instruments, and global_attributes yaml files will need to be updated with relevant metadata for each deployment; sensor_defs.yml only needs to be updated if Teledyne adds new sensors to the gliders.

See [here](https://github.com/kerfoot/gdm/wiki/GliderDataModel-Configuration-Files#contents) in the gdm wiki for more details.

# Processing

A sample shell script that can be run on the glider-poc VM can be found [here](https://github.com/us-amlr/amlr-gliders/blob/main/resources/sample-script.sh); these commands can also be copied from the sample script and run directly in the ssh window. The individual Python scripts and their input are described in more detail below

## Scrape Data from the SFMC

The [amlr_scrape_sfmc.py](https://github.com/us-amlr/amlr-gliders/blob/main/scripts/amlr_scrape_sfmc.py) script rsyncs files from sfmc to a temporary directory on the VM, and copies appropriate files to their proper location in the relevant glider deployment directory in the glider deployment bucket. 

The script requires at least the deployment and project names; all other arguments have defaults specific to the AMLR Dev project. See the [argument documentation](https://github.com/us-amlr/amlr-gliders/blob/main/scripts/amlr_scrape_sfmc.py#L148) for more details.

```bash
amlr-gliders/scripts/amlr_scrape_sfmc.py amlr07-20221025 SANDIEGO

```

## Convert Binary Files to Ascii

The [amlr_binary_to_dba.py](https://github.com/us-amlr/amlr-gliders/blob/main/scripts/amlr_binary_to_dba.py) script is a wrapper around the cac2lower.sh and processDbds.sh shell scripts written by John Kerfoot to make all cache files lowercase and convert binary files to Ascii, respectively. 

This script requires that the glider deployment bucket be mounted on the VM (at the bucket_path argument). The script runs the provided processDbds.sh file on the 'binary' folder for the given deployment/mode, and attempts to write the output files to the relevant 'ascii' folder. For instance, in the below command the script attembs to convert all binary files in 'amlr-gliders-deployments-dev/SANDIEGO/2022/amlr07-20221025/glider/data/in/binary/rt' to ascii files, and then write the ascii files to 'amlr-gliders-deployments-dev/SANDIEGO/2022/amlr07-20221025/glider/data/in/ascii/rt'.

```bash
amlr-gliders/scripts/amlr_binary_to_dba.py amlr07-20221025 SANDIEGO --mode=rt --bucket_path=amlr-gliders-deployments-dev --processDbds_file=amlr-gliders/resources/processDbds_usamlr.sh
```

See the [argument documentation](https://github.com/us-amlr/amlr-gliders/blob/main/scripts/amlr_binary_to_dba.py#L141) for more details.

## DBA Files to NetCDF

The [amlr_process_dba_to_nc.py](https://github.com/us-amlr/amlr-gliders/blob/main/scripts/amlr_process_dba_to_nc.py) script processes raw (ascii) AMLR glider data using the gdm package. Depending on the flags passed to the script (described below), various NetCDF files and intermediate data products may also be created. 

The standard processing workflow is as follows:

1) Create a GliderDataModel object from the config files.
2) Parse all DBA files into two data frames: one with profile metadata, and one with the trajectory (glider) data. This is done via parallel processing, using the number of cores specified byt he --numcores argument.
3) Write these two data frames to two [parquet files](https://arrow.apache.org/docs/python/parquet.html) at 'glider-YYYYmmdd/glider/data/tmp'. Parsing the DBA files is one of the longer steps of this process, and thus saving these intermediate files allows the script to quickly read in the data using the --loadfromtmp flag if the script needs to be rerun. This also allows users to read in these parquet files if preferred over NetCDF files.
4) Do very basic data cleanup: make all sensor names lowercase, remove any gldier data that could not be processed (i.e., with timestamps of 1970-01-01), and remove any duplicate timestamps.
5) Create interpolated variables for depth (calculated fromCTD measurements) and the following measured sensor values: m_depth, m_pitch, and m_roll. 
6) Create/write intermediate or output products as specified. See [below](#data-products) for more details.

See the [argument documentation](https://github.com/us-amlr/amlr-gliders/blob/main/scripts/amlr_process_dba_to_nc.py#L118) for more details. Sample run:

```bash
amlr-gliders/scripts/amlr_process_glider.py amlr07-20221025 SANDIEGO --mode=rt --bucket_path=amlr-gliders-deployments-dev --numcores=16 --write_trajectory
```

### Data Products

The amlr_process_dba_to_nc.py script contains several flags that let the user specify which data products they wish to create:

* NetCDF files for the IOOS NGDAC: TODO, in development. Will indicate if NGDAC-compliant NetCDF files (one per profile) should be written to 'glider-YYYYmmdd/glider/data/out/nc/ngdac'

* Trajectory (timeseries) NetCDF files: If the --write_trajectory flag is passed to amlr_process_dba_to_nc.py, the script will use the gdm feature [to_timeseries_dataset](https://github.com/kerfoot/gdm/wiki/Cookbook#exporting) to convert the gdm object to an xarray dataset. The script will then write that xarray dataset to two NetCDF files in the '' folder a '-trajectory-full.nc' NetCDF file with all 1000+ sensor variables, and a '-trajectory.nc' NetCDF file with only the most commonly used variables (listed [here](https://github.com/us-amlr/amlr-gliders/blob/main/amlrgliders/process.py#L227)). These NetCDF files will be written to 'glider-YYYYmmdd/glider/data/out/nc/trajectory'.

* Files for acoustic processing: If the --write_acoustics flag is passed to amlr_process_dba_to_nc.py, the script will use the amlr_acoustics function in the [amlrgliders.process.py module](https://github.com/us-amlr/amlr-gliders/blob/main/amlrgliders/process.py) to generate the files needed for processing AMLR acoustic data in Echoview. These files (pitch, roll, GPS, depth) are written to 'glider-YYYYmmdd/glider/data/out/acoustics'.

* Imagery metadata file: If the --write_imagery flag is passed to amlr_process_dba_to_nc.py, the script will use the amlr_imagery function in the [amlrgliders.process.py module](https://github.com/us-amlr/amlr-gliders/blob/main/amlrgliders/process.py) to extract date/times from the imagery file names, match these timestamps up with the glider data, and write a CSV file to 'glider-YYYYmmdd/glider/data/out/cameras' with the metadata (e.g., depth) for each image. Note that if the --write_imagery flag is passed, then --imagery_path argument (the path to the mounted imagery bucket) must be provided as well.
