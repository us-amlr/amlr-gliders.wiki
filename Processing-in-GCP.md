The amlr-gliders repo is structured such that Python functions in the module [amlrgliders](https://github.com/us-amlr/amlr-gliders/tree/main/amlrgliders) are called by Python [scripts](https://github.com/us-amlr/amlr-gliders/tree/main/scripts), created using [argparse](https://towardsdatascience.com/a-simple-guide-to-command-line-arguments-with-argparse-6824c30ab1c3), that can be run from the command line. Including these scripts in the repo allows users to run the scripts on VMs to easily process data, rather than having to do everything by hand from, e.g., a Jupyter notebook.

There are currently three scripts: 

1) Scraping data from the SFMC, and copying that data (e.g., sbd/tbd/ad2 files) to appropriate places in the relevant glider deployment directory.
2) Using an adapted version of John Kerfoot's processDbds.sh script to convert Slocum binary files to Ascii DBA files.
3) Use [gdm](https://github.com/kerfoot/gdm) to parse DBA files and write NetCDF files and AMLR-specific intermediate data products.

This page describes how these scripts can be used to process AMLR glider data in the AMLR GCP project. See the [installation page](https://github.com/us-amlr/amlr-gliders/wiki/Installation#google-cloud---vm) for how to install amlr-gliders on a GCP VM.

[Todo](https://github.com/us-amlr/amlr-gliders/issues/2): add test files to the repo to use in the below examples.

# Checklist to Process Glider Data

See below for more details on each step

- Create the deployment folder in the glider deployemnt bucket
- Ensure the deployment folder has the gdm config files
- Create VM in GCP, and provision the VM
- SSH into VM and run startup script
- Process!

# Deployment Config Files

To process data and write outputs with appropriate metadata, amlr-gliders requires that each deployment have four yaml metadata files. As described in the [AMLR Glider Directory Structure](https://docs.google.com/document/d/1X5DB4rQRBhBqnFdAAY_5Eyh_yPjG3UZ43Ga7ZGWcSsg/edit?usp=sharing), these files live in 'glider-YYYYmmdd/glider/config/gdm' and must be part of each glider deployment directory. 

Templates for these files (deployment.yml, instruments.yml, sensor_defs.yml, and global_attributes.yml) are in the [amlr-gliders/resources](https://github.com/us-amlr/amlr-gliders/tree/main/resources/config-templates) folder. Files will need to be updated as described in [this doc](https://docs.google.com/document/d/17rSzdOhsWRPvI_hirdmBVX0ohZ3S_M-HzMBHoe9izbU/edit?usp=sharing): the deployment, instruments, and global_attributes yaml files will need to be updated with relevant metadata for each deployment, while sensor_defs.yml only needs to be updated if Teledyne adds new sensors to the gliders.

See the [gdm config wiki page](https://github.com/kerfoot/gdm/wiki/GliderDataModel-Configuration-Files#contents) for more details.

# Provisioning the VM

Create a VM named 'glider-proc' in the AMLR Dev GCP project and run the following commands to provision the VM. These commands are not generalized, and thus must be run from Sam's Cloud Shell. To provision from another source, users must changes the [install script path](https://github.com/us-amlr/amlr-gcp-terraform/blob/main/scripts/install_gce_glider_proc.sh) in the `gcloud compute scp` command.

```bash
VM=glider-proc && ZONE=us-east4-b && SCRIPT=install_gce_glider_proc.sh && GROUP=amlr-gliders

# Update users as necessary
gcloud compute ssh $VM --zone=$ZONE \
	--command="sudo groupadd $GROUP && sudo usermod -a -G $GROUP sam_woodman_noaa_gov"

# If users alreday exist, just add them to group
gcloud compute ssh $VM --zone=$ZONE \
	--command="sudo usermod -a -G $GROUP anthony_cossio_noaa_gov \
		&& sudo usermod -a -G $GROUP jen_walsh_noaa_gov \
		&& sudo usermod -a -G $GROUP george_cutter_noaa_gov"

# If the above command fails, add new users
gcloud compute ssh $VM --zone=$ZONE \
	--command="sudo useradd -m -g $GROUP anthony_cossio_noaa_gov \
		&& sudo useradd -m -g $GROUP jen_walsh_noaa_gov \
		&& sudo useradd -m -g $GROUP george_cutter_noaa_gov"

# restart toensure groups are ready, and that apt-get won't run into 'process locked' issues
gcloud compute instances stop $VM --zone=$ZONE && gcloud compute instances start $VM --zone=$ZONE

# Use scp rather than downloading from GitHub because of private repo
gcloud compute scp /home/sam_woodman/amlr-gcp-terraform/scripts/$SCRIPT $VM:/home/sam_woodman_noaa_gov/$SCRIPT --zone=$ZONE
gcloud compute ssh $VM --zone=$ZONE --command="chmod +x ~/$SCRIPT && ./$SCRIPT"
# For interactive questions from miniconda install:
	# Install path: /opt/anaconda/miniconda3
	# Respond 'yes' to conda init question

# Must run conda setup commands after sshing into VM
gcloud compute ssh $VM --zone=$ZONE 
# From within the VM:
conda deactivate \
	&& conda config --set auto_activate_base false \
	&& conda update -yn base -c defaults conda \
	&& conda install -n base conda-libmamba-solver \
	&& conda config --set solver libmamba \
	&& conda env create -f /opt/amlr-gliders/environment.yml \
	&& conda activate amlr-gliders \
	&& pip install -e /opt/amlr-gliders
# New things are in /opt, so update permissions again
GROUP=amlr-gliders && sudo chgrp -R $GROUP /opt/anaconda && sudo chmod 770 -R /opt/anaconda


# From in the VM, ssh into the SFMC from the command line once to add the SFMC as a trusted address
```

# New Users

On their first time ssh'ing into the VM (i.e., clicking the 'SSH' button , each new user must:

1) Run: `echo export PATH="/opt/anaconda/miniconda3/bin:\$PATH" >> .bashrc` to add conda to the user PATH
2) Run: `source ~/.bashrc`
3) Run: `conda init`
4) Check the setup by running: `conda env list` and making sure that amlr-gliders is listed.

You should see no output for 1 and 2, but should for 3 that includes several lines with 'no change ...'. Note that you may hit an error the first time you run `conda init`; if this happens, exit the command with ctrl-c, and run the `conda inti` command again.

# Processing

A sample shell script that can be run on the glider-poc VM can be found [here](https://github.com/us-amlr/amlr-gliders/blob/main/resources/sample-script.sh); these commands can also be copied from the sample script and run directly in the ssh window. The individual Python scripts and their inputs are described in more detail on the [Scripts page](https://github.com/us-amlr/amlr-gliders/wiki/Scripts).

As noted in the sample script, two commands must be run on the glider-proc VM before running any of the below scripts: 

```bash
/opt/startup_glider_proc.sh
conda activate amlr-gliders
```

These commands 1) use gcsfuse to mount the glider deployment and raw imagery buckets, and 2) activate the amlr-gliders conda environment. 

## Scrape Files from the SFMC

Rsync files from the SFMC to the VM, and then copy specified files (described [here](https://github.com/us-amlr/amlr-gliders/wiki/Processing-in-GCP#scrape-data-from-the-sfmc)) to the glider deployment folder in the glider deployments directory.

```bash
/opt/amlr-gliders/scripts/amlr_scrape_sfmc.py amlr07-20221025 SANDIEGO

```

## Convert Binary Files to Ascii

Convert Slocum binary files to ascii DBA files. 

This script requires that the glider deployment bucket be mounted on the VM (at the bucket_path argument). The script runs the provided processDbds_usamlr.sh file on the 'binary' folder for the given deployment/mode, and attempts to write the output files to the relevant 'ascii' folder. For instance, in the below command the script attembs to convert all binary files in 'amlr-gliders-deployments-dev/SANDIEGO/2022/amlr07-20221025/glider/data/in/binary/rt' to ascii files, and then write the ascii files to 'amlr-gliders-deployments-dev/SANDIEGO/2022/amlr07-20221025/glider/data/in/ascii/rt'.

```bash
/opt/amlr-gliders/scripts/amlr_binary_to_dba.py amlr07-20221025 SANDIEGO rt --bucket_path=amlr-gliders-deployments-dev --processDbds_file=amlr-gliders/resources/processDbds_usamlr.sh
```

## DBA Files to NetCDF

Parse DBA files (with minor data cleaning), write data products as specified, and returned the parsed data. 

```bash
/opt/amlr-gliders/scripts/amlr_process_dba_to_nc.py amlr07-20221025 SANDIEGO rt --bucket_path=amlr-gliders-deployments-dev --write_trajectory
```

### Data Cleaning and Calculations

This section describes any changes made to the raw glider sensor data, i.e, situations where the output data has anything other than the raw sensor values.

gdm performs some data cleaning:

* Replace all latitude values not between (inclusive) 90 and -90 with NaN
* Replace all longitude values not between (inclusive) 180 and -180 with NaN
* Replace all pressure sensor values less than 0 with NaN. A 'pressure sensor' is any variables with units of 'bar', such as 'm_pressure'

gdm also performs some data calculations and creates new columns described [here](https://github.com/kerfoot/gdm/wiki/Cookbook#parsing-dbas). gdm uses the [gsw package](https://github.com/TEOS-10/GSW-Python) for CTD calculations, and the [interpolate](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.interpolate.html) function with the linear method to interpolate lat and lon values. Note that in the gdm object, the interpolated lat/lon columns are named ilatitude and ilongitude, respectively, but they are renamed as simply lat and lon in NetCDF outputs to align with CF standard names.

The [amlr_gdm function](https://github.com/us-amlr/amlr-gliders/blob/main/amlrgliders/process.py) from amlr-gliders also uses [interpolate](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.interpolate.html) (also with the linear method) to calculate several interpolated values for depth (new column idepth), m_depth (imdepth), m_pitch (impitch), and m_roll (imroll). If desired, more variables can be interpolated and included in the default outputs.

The interpolated values are generally what are used to generate the data products described below.

### Data Products

The amlr_process_dba_to_nc.py script contains several flags that let the user specify which data products they wish to create:

#### NetCDF Files

NetCDF files for the IOOS NGDAC: TODO, in development. Will indicate if NGDAC-compliant NetCDF files (one per profile) should be written to 'glider-YYYYmmdd/glider/data/out/nc/ngdac'

If the --write_trajectory flag is passed, the script will use the gdm feature [to_timeseries_dataset](https://github.com/kerfoot/gdm/wiki/Cookbook#exporting) to convert the gdm object to an xarray dataset. The script will then write that xarray dataset to two NetCDF files in the 'glider/data/out/trajectory' folder: 1) a '-trajectory-full.nc' NetCDF file with all 1000+ sensor variables, and 2) a '-trajectory.nc' NetCDF file with only the most commonly used variables (listed [here](https://github.com/us-amlr/amlr-gliders/blob/main/amlrgliders/process.py#L209-L216)).

#### Acoustics

If the --write_acoustics flag is passed, the script will use the amlr_acoustics function in the module [amlrgliders.process](https://github.com/us-amlr/amlr-gliders/blob/main/amlrgliders/process.py) to generate the files needed for processing AMLR acoustic data in Echoview. These files (pitch, roll, GPS, depth) are written to 'glider-YYYYmmdd/glider/data/out/acoustics'. 

Note that these files are generated using interpolated variables, specifically: idepth, imroll, impitch, ilatitude, and ilongitude.

#### Imagery

If the --write_imagery flag is passed, the script will use the amlr_imagery function in the module [amlrgliders.process](https://github.com/us-amlr/amlr-gliders/blob/main/amlrgliders/process.py) to extract date/times from the imagery file names, match these timestamps up with the glider data, and write a CSV file to 'glider-YYYYmmdd/glider/data/out/cameras' with the metadata (e.g., depth) for each image. 

To match up the image timestamps with the glider data, amlr_imagery uses the [sel function](https://docs.xarray.dev/en/stable/generated/xarray.DataArray.sel.html) with method 'nearest'. The output files includes a column 'diff_dt_seconds' that represents the difference between the image datetime and the glider datetime in seconds; note that if this value is greater than a few seconds then the glider data might not be representative of the conditions at the time the image was taken.

Note that this files is generated using interpolated variables, specifically: idepth, imroll, impitch, ilatitude, and ilongitude.
