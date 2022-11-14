Users can install the amlr-gliders package, and/or install the [amlr-gliders conda environment](https://github.com/us-amlr/amlr-gliders/blob/main/environment.yml) (see a general description of conda environments [here](https://docs.conda.io/projects/conda/en/latest/user-guide/concepts/environments.html)). The conda environment also includes jupyterlab, and glider data processing packages such as GliderTools. 

The following represents the recommended ways to install the amlr-gliders conda environment and package locally, for several different situations:

# Local

1) Clone the amlr-gliders repo to your local machine using your preferred method (e.g., [GitHub Desktop](https://desktop.github.com/))
2) Open the [Anaconda Navigator](https://www.anaconda.com/)
3) Launch the CMD.exe Prompt, and run the following commands. Make sure to update the path to the amlr-gliders/environment.yml file and the amlr-gliders folder

```bash
# Make conda environments accessible from JupyterLab. This only has to be run once
pip install nb_conda

# Create and activate the amlr-gliders conda environment
# make sure the path for environment.yml is correct/complete
conda env create -f amlr-gliders/environment.yml
conda activate amlr-gliders

# install amlr-gliders package
# make sure the path to the amlr-gliders repo folder is correct/complete
pip install -e amlr-gliders
```

You can now, for instance, open jupyter lab and select the amlr-gliders kernel. From the Anaconda command prompt (CMD.exe Prompt):

```bash
conda activate amlr-gliders
jupyter lab
```

This will open an instance of jupyter lab. Open a new notebook and select the 'amlr-gliders' kernel

# Google Cloud - Notebook

Similar to local installation, theoretically users should be able to open a terminal window after creating a GCP notebook and run the commands to create the amlr-gliders conda environment and install the amlr-gliders package as in the 'local' section. However, sometimes this causes permissions issues, and thus it may sometimes be easier (but less reproducible) to install packages by running, e.g., `% pip install Glidertools` in a Notebook.

# Google Cloud - VM

Within the AMLR GCP Dev project...

TODO: update

The following<!--  commands are run by Sam in his Cloud Shell environment to do necessary Linux VM management to be able to use the  amlr-gliders package on the glider-proc VM in GCP:

```bash
VM=glider-proc 
ZONE=us-east4-b 
SCRIPT1=install_gce_glider_proc_pt1.sh
SCRIPT2=install_gce_glider_proc_pt2.sh

gcloud compute scp /home/sam_woodman/amlr-gcp-terraform/scripts/$SCRIPT1 $VM:/home/sam_woodman_noaa_gov/$SCRIPT1 --zone=$ZONE
gcloud compute scp /home/sam_woodman/amlr-gcp-terraform/scripts/$SCRIPT2 $VM:/home/sam_woodman_noaa_gov/$SCRIPT2 --zone=$ZONE
gcloud compute ssh $VM --zone=$ZONE --command="chmod +x ~/$SCRIPT1 && ./$SCRIPT1"
gcloud compute instances stop $VM --zone=$ZONE && gcloud compute instances start $VM --zone=$ZONE
gcloud compute ssh $VM --zone=$ZONE --command="chmod +x ~/$SCRIPT2 && ./$SCRIPT2"
```

The install scripts are [here (pt 1)](https://github.com/us-amlr/amlr-gcp-terraform/blob/main/scripts/install_gce_glider_proc_pt1.sh) and [here (pt 2)](https://github.com/us-amlr/amlr-gcp-terraform/blob/main/scripts/install_gce_glider_proc_pt2.sh).

TODO: there are additional steps for  -->other users (i.e., other than Sam) to be able to run amlr-glider scripts on glider-proc.
