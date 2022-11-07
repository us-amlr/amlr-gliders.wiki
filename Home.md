Welcome to the amlr-gliders wiki!

# Contents

* Background
* Repo Structure
* Deployment Configuration
* Processing in GCP

# Background

The [AERD](https://www.fisheries.noaa.gov/about/antarctic-ecosystem-research-division-southwest-fisheries-science-center) glider team is transitioning to using the Cloud for glider and glider sensor data storage and processing. This has required developing tools in Cloud-friendly language, specifically Python, that rely on consistent data organization.

The us-amlr/amlr-gliders repo contains Python functions, contained in the amlrgliders package, and shell scripts to process AMLR glider data and output necessary data products. These functions and scripts depend on the AMLR Glider Directory Structure (link todo), and have been designed to run both locally and in the Cloud (i.e., in the AMLR GCP project). The main processing code relies heavily on [gdm](https://github.com/kerfoot/gdm), a platform agnostic data model for profiling ocean gliders written by John Kerfoot. 

# Repo Contents

This page describes the contents of the [amlr-gliders repo](https://github.com/us-amlr/amlr-gliders).

## General

The amlr-gliders repo attempts to follow Python repo structure best practices: 

* The [amlrgliders module](https://github.com/us-amlr/amlr-gliders/tree/main/amlrgliders) contains Python functions used during processing. 
* The [notebooks folder](https://github.com/us-amlr/amlr-gliders/tree/main/notebooks) contains sample notebooks intended to be a starting point for additional glider data processing or explanation steps. These notebooks are described in detail [below](#notebooks).
* The [resources folder](https://github.com/us-amlr/amlr-gliders/tree/main/resources) contains 

## Notebooks

## Resources
