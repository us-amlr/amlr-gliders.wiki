Welcome to the amlr-gliders wiki!

## Background

The [AERD](https://www.fisheries.noaa.gov/about/antarctic-ecosystem-research-division-southwest-fisheries-science-center) glider team is transitioning to using the Cloud for glider and glider sensor data storage and processing. This has required developing tools in Cloud-friendly language, specifically Python, that rely on consistent data organization.

The us-amlr/amlr-gliders repo contains Python functions, contained in the amlrgliders package, and shell scripts to process AMLR glider data and output necessary data products. These functions and scripts depend on the AMLR Glider Directory Structure (link todo), and have been designed to run both locally and in the Cloud (i.e., in the AMLR GCP project). The main processing code relies heavily on [gdm](https://github.com/kerfoot/gdm), a platform agnostic data model for profiling ocean gliders written by John Kerfoot. 

## Wiki Contents

* Repo Contents
* Deployment Configuration
* Processing in GCP
