## Prerequisites

- OS: GNU Linux / Mac (though it's not tested for Mac yet - it _**should**_ work there)
- Python 3.8.15 (or higher)

If you are running on a cluster (where usually several versions are available) make sure to load a given Python 3 version.

## Get started
First, we start by cloning the repository into a folder on our filesystem on your local machine (can be also the cluster).
```sh
git clone https://github.com/tcastrignan/HPC-Annotator
```
After that, you will need execute the following commands, giving execution permissions to all scripts.
```sh
cd HPC-Annotator
chmod 777 *.[sp][hy] && dos2unix *.sh
```
So we extract the virtual environment.
```sh
tar -zxf hpc_annotator.tar.gz && chmod 777 *.[sp][hy] && dos2unix *.sh && rm hpc_annotator.tar.gz
```

The software does not require an installation process.