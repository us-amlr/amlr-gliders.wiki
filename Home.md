Welcome to the amlr-gliders wiki!

See the pages navigation menu to the right for a complete list of wiki pages and contents.

# Contents

* [Background](#background)
* [Repo Contents](#repo-contents)

# Background

The [AERD](https://www.fisheries.noaa.gov/about/antarctic-ecosystem-research-division-southwest-fisheries-science-center) glider team is transitioning to using the Cloud for glider and glider sensor data storage and processing. This has necessitated developing tools in Cloud-friendly languages, specifically Python, that rely on consistent data organization and utilize existing tools for AMLR-specific needs.

The us-amlr/amlr-gliders repo contains the python module amlrgliders, Python and shell scripts, and other resources to process AMLR glider data and output necessary data products. These functions and scripts depend on the [AMLR Glider Directory Structure](https://docs.google.com/document/d/1X5DB4rQRBhBqnFdAAY_5Eyh_yPjG3UZ43Ga7ZGWcSsg/edit?usp=sharing), and have been designed to run both locally and in the Cloud (i.e., in the AMLR GCP project). The main processing code relies heavily on [gdm](https://github.com/kerfoot/gdm), a platform agnostic data model for profiling ocean gliders written by John Kerfoot. As described in the [gdm wiki](https://github.com/kerfoot/gdm/wiki), gdm parses Slocum dba files into [pandas DataFrames](https://pandas.pydata.org/docs/reference/frame.html) and [xarray Datasets](http://xarray.pydata.org/en/stable/data-structures.html#dataset), allowing users to both easily export these data to NetCDF files and use other pandas/xarray-dependent data processing and quality control packages such as [GliderTools](https://github.com/GliderToolsCommunity/GliderTools).

# Terminology

* deployment: The name of the deployment. For AMLR deployments this is glider-YYYYmmdd, e.g., amlr01-20220101.
* project: The name of the AMLR project. Must be one of 'FREEBYRD', 'REFOCUS', or 'SANDIEGO'.
* mode: 'delayed' or 'rt'. Usually to indicate if dealyed or realtime data is being used in current processing script.
* 'glider-YYYYmmdd': the top level folder of a AMLR glider deployment directory (described [here](https://github.com/us-amlr/amlr-gliders/wiki/AMLR-Glider-Directory-Structure))

# Repo Contents

The amlr-gliders repo attempts to follow Python repo structure best practices. This repo contains the following:

## amlrgliders

The [amlrgliders module](https://github.com/us-amlr/amlr-gliders/tree/main/amlrgliders) contains functions used by the amlr-gliders [scripts](#scripts) to process AMLR glider data and write data products. This includes functions to, for instance, create the gdm object or write intermediate products needed for acoustic data processing, as well as to scrape real-time data from the SFMC.

## notebooks

The [notebooks folder](https://github.com/us-amlr/amlr-gliders/tree/main/notebooks) contains sample notebooks for additional glider data processing or explanation steps. These notebooks are intended to be a starting point for users to develop their own notebooks for specific projects. Sample notebooks include:

* todo: notebook descriptions

See todo for more information about creating your own Notebook.

## resources

The [resources folder](https://github.com/us-amlr/amlr-gliders/tree/main/resources) contains non-Python processing tools and example files/templates. Specifically:

* config-templates: Folder containing the AMLR templates for [gdm config files](https://github.com/kerfoot/gdm/wiki/GliderDataModel-Configuration-Files). See [here](https://github.com/us-amlr/amlr-gliders/wiki/Processing-in-GCP#deployment-configuration) for more information.

* processDbds_usamlr.sh: The amlr-gliders scripts utilize the [kerfoot/slocum](https://github.com/kerfoot/slocum) repo to convert Slocum binary files to DBA files that can be parsed by gdm. This repo contains the [executables](https://github.com/kerfoot/slocum/tree/master/linux-bin) provided by Teledyne, as well as [shell scripts](https://github.com/kerfoot/slocum/tree/master/bin2ascii) that serve as wrappers around the executables. While we can run the cac2lower script as written in the slocum repo, the processDbds script required several AMLR/GCP-specific edits and thus was included directly in this repo.

* sample-script.sh: a sample of a potential script to run on the GCP VM to scrape files from the SFMC (if necessary), convert the binary files to ascii, and process the glider data.

* local_amlr07_test.py and list_image_files.R: scripts used for testing that should not be used for any production actions.

## scripts

The [scripts folder](https://github.com/us-amlr/amlr-gliders/wiki/Scripts) contains Python scripts for various AMLR glider data processing steps.

For details about the Python scripts, see the [Scripts page](https://github.com/us-amlr/amlr-gliders/wiki/Scripts). See the [Processing in GCP page](https://github.com/us-amlr/amlr-gliders/wiki/Processing-in-GCP) for details about how to use these scripts.

## Other files

Other files in the repo are for installing the conda environment with all required packages, or for installing the amlr-gliders package. See [Installation](https://github.com/us-amlr/amlr-gliders/wiki/Installation) for more details.

* The environment.yml file can be used to create an amlr-gliders [conda environment](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html), with all required packages installed. 

* The requirements.txt and setup.py files allow users to use [pip](https://pip.pypa.io/en/stable/) to [install](https://pip.pypa.io/en/stable/topics/local-project-installs/) the amlr-gliders package locally.
