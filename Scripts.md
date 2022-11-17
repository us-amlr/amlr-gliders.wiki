The [amlr-gliders scripts](https://github.com/us-amlr/amlr-gliders/tree/main/scripts) contain both required positional arguments, and optional arguments. Positional arguments do not have any '-' in their names below, and are indicated in the docs with text such as 'first argument'. Arguments that begin with '--' in the docs below are optional arguments. 

Note that positional arguments can still be named in the command line command. For instance, the 'mode' argument could be specified via `--mode=rt`.

See [this page](https://github.com/us-amlr/amlr-gliders/wiki/Processing-in-GCP) for examples of using these scripts.

# amlr_scrape_sfmc.py

The [amlr_scrape_sfmc.py](https://github.com/us-amlr/amlr-gliders/blob/main/scripts/amlr_scrape_sfmc.py) script uses [rsync](https://en.wikipedia.org/wiki/Rsync) to scrape files from the [SFMC](https://sfmc.webbresearch.com/sfmc) to a temporary directory on the VM. It then copies appropriate files to their defined location in the relevant glider deployment directory in the glider deployment bucket. 

Currently this script copies specific files, identified by their file extensions, to different locations in the amlr-gliders-deployments-dev bucket: 

1) copies cache (.cac) files to the cache bucket folder.
2) copies std/tbd files to 'glider/data/in/binary/rt' in the relevant glider deployment folder
3) copies ad2 files to to 'sensors/nortek/data/in/rt' in the relevant glider deployment folder

Input arguments:

* deployment: First argument; deployment name, e.g. amlr03-20220425

* project: Second argument; glider project name. Must be one of 'FREEBYRD', 'REFOCUS', or 'SANDIEGO'.

* --sfmcpath: The SFMC directory on the current machine to which the files from the SFMC will be copied to. The default is '/home/sam_woodman_noaa_gov/sfmc', for use on the GCP glider-proc VM.

* --sfmcpwd: The file that contains the SFMC password for the rsync with the SFMC.

* --gcpproject: The GCP project ID. the default is the ID of the AMLR Dev project. 

* --gcpbucket: The GCP glider deployments bucket name. The default, specific to the AMLR Dev project, is 'amlr-gliders-deployments-dev'.

* --gcpsecret: The GCP secret ID that contains the SFMC password for the rsync with the SFMC.

* --loglevel: [Verbosity level](https://docs.python.org/3/howto/logging.html) of the script; one of 'debug', 'info', 'warning', 'error', 'critical'. The default is 'info'.

# amlr_binary_to_dba.py

The amlr_binary_to_dba.py script is a wrapper around the cac2lower.sh and processDbds.sh shell scripts written by John Kerfoot to make all cache files lowercase and convert binary files to ascii, respectively.

Input arguments:

* deployment: First argument; deployment name, e.g. amlr03-20220425

* project: Second argument; glider project name. Must be one of 'FREEBYRD', 'REFOCUS', or 'SANDIEGO'.

* mode: Third argument; the mode of the data being processed. Must be either 'delayed' or 'rt'. Functionally, this arguments specifies which binary files will be converted to dbas. 'delayed' means dbd/ebd files will be converted, and 'rt' means sbd/tbd files will be converted.

* deployments_path: Fourth argument; the machine path to the (likely mounted) glider deployments directory. In GCP, this will be the mounted bucket path (e.g., '$HOME/amlr-gliders-deployments-dev').

* --processDbds_file: Path to the USAMLR processDbds shell script. The default is '/opt/amlr-gliders/resources/processDbds_usamlr.sh'.

* --cac2lower_file: Path to the cac2lower shell script. The default is '/opt/slocum/bin2ascii/cac2lower.sh'. 

* --loglevel: [Verbosity level](https://docs.python.org/3/howto/logging.html) of the script; one of 'debug', 'info', 'warning', 'error', 'critical'. The default is 'info'.

# amlr_process_dba_to_nc.py

The [amlr_process_dba_to_nc.py](https://github.com/us-amlr/amlr-gliders/blob/main/scripts/amlr_process_dba_to_nc.py) script processes raw (ascii) AMLR glider data using the gdm package. Depending on the arguments passed to the script (described below), various NetCDF files and intermediate data products may also be created. 

The amlr-gliders processing workflow is as follows:

1) Create a [GliderDataModel object](https://github.com/kerfoot/gdm/blob/main/gdm/__init__.py) by pointing to the config files.

2) Parse all DBA files into two data frames within the gdm object: one with profile metadata, and one with the trajectory (glider) data. This is done via parallel processing, using the number of cores specified by the --numcores argument. Note that gdm adds several additional columns in addition to the native sensors contained in the raw data file; these columns are described [here](https://github.com/kerfoot/gdm/wiki/Cookbook#parsing-dbas). 

3) Write these two data frames to two [parquet files](https://arrow.apache.org/docs/python/parquet.html) at 'glider-YYYYmmdd/glider/data/tmp'. Parsing the DBA files is one of the longer steps of this process, and thus saving these intermediate files allows the script to quickly read in the data using the --loadfromtmp flag if the script needs to be rerun, for instance to write a new output file. This also allows users to read in these parquet files, if preferred over NetCDF files. Note the additional processing steps described in step 4 have not been performed on the data stored in these parquet files.

4) Do very basic data cleanup: make all sensor names lowercase, remove any glider data that could not be processed (i.e., with timestamps of 1970-01-01), and remove any duplicate timestamps.

5) Create interpolated variables for depth (calculated from CTD measurements) and the following measured sensor values: m_depth, m_pitch, and m_roll. These interpolated variables all have an i prefix, e.g., idepth, imdepth, and impitch. Note that as described [here](https://github.com/kerfoot/gdm/wiki/Cookbook#parsing-dbas), gdm already created linearly interpolated latitude and longitude columns (ilatitude and ilongitude).

6) Create/write intermediate or output products as specified. The data products are described in more detail [here](https://github.com/us-amlr/amlr-gliders/wiki/Processing-in-GCP#data-products).

Input arguments:

* deployment: First argument; deployment name, e.g. amlr03-20220425

* project: Second argument; glider project name. Must be one of 'FREEBYRD', 'REFOCUS', or 'SANDIEGO'.

* mode: Third argument; the mode of the data being processed. Must be either 'delayed' or 'rt'. Functionally, 'delayed' means DBA files created from dbd/ebd files will be used, and 'rt' means DBA files from sbd/tbd files will be used.

* deployments_path: Fourth argument; the machine path to the (likely mounted) glider deployments directory. In GCP, this will be the mounted bucket path (e.g., '$HOME/amlr-gliders-deployments-dev').

* --numcores: The number of cores to use when processing. If greater than 1, parallel processing using the [multiprocessing](https://docs.python.org/3/library/multiprocessing.html) module will be used to parse DBA files and write NGDAC files. The default value is 0, which means that all possible cores will be used. If user-provided, this argument must be between 1 and the number of cores of the current machine. 

* --loadfromtmp: Boolean flag; indicates if the gdm object should be created from parquet files in the glider-YYYYmmdd/data/tmp directory. Default (i.e., if the flag is not included) is false.

* --write_trajectory: Boolean flag; indicates if the trajectory nc files should be written in the glider-YYYYmmdd/data/out/nc/trajectory directory. Default (i.e., if the flag is not included) is false.

* --write_ngdac: Boolean flag; indicates if the NGDAC nc files should be written in the glider-YYYYmmdd/data/out/nc/ngdac directory. Default (i.e., if the flag is not included) is false.

* --write_acoustics: Boolean flag; indicates if the files for acoustic processing should be written in the glider-YYYYmmdd/data/out/acoustics directory. Default (i.e., if the flag is not included) is false.

* --write_imagery: Boolean flag; indicates if the imagery metadata file(s) should be written in the glider-YYYYmmdd/data/out/cameras directory. Default (i.e., if the flag is not included) is false. If true, then the --imagery_path argument must also be provided.

* --imagery_path: The machine path to the (likely mounted) imagery directory. In GCP, this will be the mounted bucket path (e.g., '$HOME/amlr-imagery-raw-dev'). Will be ignored unless the --write_imagery flag is passed.

* --loglevel: [Verbosity level](https://docs.python.org/3/howto/logging.html) of the script; one of 'debug', 'info', 'warning', 'error', 'critical'. The default is 'info'.
