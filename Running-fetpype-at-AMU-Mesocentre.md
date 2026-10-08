## Environment setup

If you try to install fetpype at the AMU Mesocenter, you may encounter errors with the GCC compiler when installing the packages. You must create a specific Python virtual environment to set specific version of packages. Hereafter, you will find instructions to setup a virtual environment that allow you to install fetpype. Note that newer versions of packages or Python may work but was not tested yet. Feel free to add your own virtual environment specification that works at the Mesocentre.

### Using Conda

First, install Conda via [Miniforge](https://conda-forge.org/download/):

```bash
wget "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"

bash Miniforge3-$(uname)-$(uname -m).sh
```

(You may specify a custom installation directory; otherwise, it defaults to your home folder).

Reload your configuration to apply changes:

```bash
source $HOME/.bashrc
```

Create and activate the environment:

```bash
conda create -n fetpype python=3.9 pandas=1.5
conda activate fetpype
```

Alternatively, you can use a .yaml file via conda env create -f environment.yaml. See the yaml file [here](https://github.com/fetpype/fetpype/wiki/Running-fetpype-at-AMU-Mesocentre/_edit#conda).

_\[07/2026\] Note: these specific versions are confirmed to work with the Mesocentre GCC. You can get newer versions by loading the last version of GCC compiler with `module load gcc/15.2.0` but we cannot guarantee that everything will work well. If you find newer package version working, please, share the environment specification on this wiki page._


## Installing fetpype

With your environment active, clone the repository and install the package:

```bash
cd /scratch/<user_id>
git clone https://github.com/fetpype/fetpype
cd fetpype
pip install -e .
```

## Running the pipeline

Since Docker is unavailable at Mesocentre, we will run the pipeline with Singularity.

### Generating Singularity images

Create a storage directory and pull the required Singularity images from Docker Hub:

```bash
mkdir /scratch/<user_id>/fetpype_singularity_images
cd /scratch/<user_id>/fetpype_singularity_images

singularity pull nesvor.sif docker://junshenxu/nesvor:v0.5.0
singularity pull niftymic.sif docker://renbem/niftymic:latest
singularity pull svrtk.sif docker://fetalsvrtk/svrtk:general_auto_amd
singularity pull bounti.sif docker://fetalsvrtk/segmentation:general_auto_amd
singularity pull fetpype_utils.sif docker://gerardmartijuan/fetpype_utils:latest
singularity pull surf_proc.sif docker://fetpype/surf_proc:latest
```

### Configuring the pipeline

Copy the provided example configuration file:

```bash
cd /scratch/<user_id>/fetpype/configs
cp example_sg_marseille.yaml myconf.yaml
```

Edit myconf.yaml to define the following paths:

- singularity_path: the directory containing your .sif images.
- singularity_mount: the host-to-container mapping. The default value is /scratch/:/scratch to ensure that the /scratch directory is accessible inside the container at the location /scratch.
- singularity_home: the path for temporary BOUNTI segmentation method processes. Do not change the path inside the container (/home/tmp_proc) but you can change the host directory (by default, /scratch/<user_id>/tmp_proc. **Do not forget to create the directory on the host system.**

Example configuration:

```yaml
container: "singularity"
singularity_path: "/scratch/<user_id>/fetpype_singularity_images"
singularity_mount: "/scratch/:/scratch"
singularity_home: "/scratch/<user_id>/tmp_proc:/home/tmp_proc"
```

In this config file, you can have access to all the pipeline parameters (see the fetpype documentation for more information). For your first run, you can  leave the default parameters.

### Connecting to a GPU node

The pipeline requires a GPU, so you need to connect to a specific partition of Mesocentre with CPU. You can launch an interactive session with the command:

```bash
srun -p volta --gres=gpu:1 --mem=32G -t 2:00:00 -A <project_id> --pty bash -i
```

It will open shell on the partition volta with 1 GPU, 32G of RAM for 2 hours (when the computational resources are available). Do not forget to fill the <project-id> on which you want that the computation time will be counted. To learn more about the slurm parameters, you can read [the Mesocentre tutorial](https://mesocentre.univ-amu.fr/slurm/) (in French).

_\[07/2026\] Other GPU partitions may cause the fetpype pipeline to crash, volta is recommended._

Load the necessary modules:

```bash
module purge
module load userspace/all
module load cuda/11.6
```

_\[07/2026\] CUDA 11.6 is installed on volta but you might need to load another cuda version on other GPU nodes (not recommanded)._

### Running the pipeline

Ensure your environment is active (conda activate fetpype), then you can execute the command fetpype_run to launch the pipeline. For instance, to run the tutorial on test_data:

```bash
fetpype_run --data /scratch/<user_id>/fetpype/test_data \
            --out /scratch/<user_id>/fetpype/test_data \
            --masks /scratch/<user_id>/fetpype/test_data/derivatives/mask \
            --config /scratch/<user_id>/fetpype/configs/myconf.yaml
```

If you need to process a lot of subjects, here an example of a Slurm script (fetpype.slurm) that use array jobs to run the pipeline in parallel for all the subjects of a csv file. The script limit the number of parallel job to 4 in order to avoid overloading the Mesocentre resources:

```bash
#!/bin/bash
#SBATCH -J <job_name>
#SBATCH -p volta
#SBATCH -N 1 # number of nodes
#SBATCH -n 4 # number of chores
#SBATCH --gres=gpu:1
#SBATCH --gres-flags=enforce-binding # active l’affinité CPU:GPU
#SBATCH --mem=32G # RAM
#SBATCH -A <project_id>
#SBATCH -t 1:00:00 # time max
#SBATCH --array=0-99%4 # 100 subjects to process with maximum 4 jobs at the same time
#SBATCH -o %x_%A_%j.out # output filename
#SBATCH -e %x_%A_%j.err # error filename

# module loading
module purge
module load userspace/all
module load cuda/11.6
# module load gcc/15.2.0 # if you need recent package version

# activate virtual environment
source ${HOME}/.bashrc
conda activate fetpype
cd /scratch/<user_id>/fetpype

# Configuration
DATA_DIR="/path/to/data/to/process"
OUTPUT_DIR="/path/to/fetpype/outputs"
CONFIG_FILE="/path/to/config.yaml"
CSV_FILE="/path/to/csv_file.csv"

# get subject and session to process from the csv file

ROW_NUMBER=$((2+SLURM_ARRAY_TASK_ID)) # remove the header of the csv file (it is often the two first lines)
row=$(sed -n "${ROW_NUMBER}p" "$CSV_FILE")
IFS=',' read -ra columns <<< "$row"
if [ ${#columns[@]} -eq 0 ]; then
    echo "The row number ${ROW_NUMBER} is empty!"
    exit 1
fi
# get subject_id and session_id that are supposed to be stored in the first and second column respectively
SUBJECT=${columns[0]:4} # remove sub-
SESSION=${columns[1]:4} # remove ses-

# running fetpype pipeline

SECONDS=0
echo "==========================================="
echo "Processing Subject: $SUBJECT, Session: $SESSION"
echo "Array Task ID: $SLURM_ARRAY_TASK_ID"
echo "Row: $ROW_NUMBER"
echo "Start Time: $(date)"
echo "==========================================="

fetpype_run \
    --data "${DATA_DIR}" \
    --out "${OUTPUT_DIR}" \
    --config "${CONFIG_FILE}" \
    --sub "${SUBJECT}" \
    --ses "${SESSION}" \
    --nprocs 1 \
    --verbose

# capture exit status
EXIT_STATUS=$?
DURATION=$SECONDS
echo "==========================================="
if [ $EXIT_STATUS -eq 0 ]; then
    echo "SUCCESS: Subject $SUBJECT, Session $SESSION completed"
else
    echo "FAILED: Subject $SUBJECT, Session $SESSION (exit code: $EXIT_STATUS)"
fi
echo "End Time: $(date)"
echo "Duration: $((DURATION/3600))h $((DURATION%3600/60))min $((DURATION%3600%60))s"
echo "==========================================="

exit $EXIT_STATUS
```

Then, you can submit the job with: sbatch fetpype.slurm. The full pipeline took in average around 15 minutes to be computed for one stack of images.

## Environment files

### Conda

Below, an example of a working environment for fetpype version 1.1.0. Copy paste to an _environment.yaml_ file and run: ```conda create -f environment.yaml```.

```yaml
name: fetpype
channels:
  - conda-forge
dependencies:
  - _openmp_mutex=4.5=20_gnu
  - bzip2=1.0.8=hda65f42_9
  - ca-certificates=2026.6.17=hbd8a1cb_0
  - gh=2.96.0=hfc2019e_0
  - ld_impl_linux-64=2.45.1=default_hbd61a6d_102
  - libblas=3.11.0=8_h4a7cf45_openblas
  - libcblas=3.11.0=8_h0358290_openblas
  - libexpat=2.8.1=hecca717_1
  - libffi=3.7.0=h3435931_0
  - libgcc=15.2.0=he0feb66_19
  - libgcc-ng=15.2.0=h69a702a_19
  - libgfortran=15.2.0=h69a702a_19
  - libgfortran5=15.2.0=h68bc16d_19
  - libgomp=15.2.0=he0feb66_19
  - liblapack=3.11.0=8_h47877c9_openblas
  - liblzma=5.8.3=hb03c661_0
  - libnsl=2.0.1=hb9d3cd8_1
  - libopenblas=0.3.33=pthreads_h94d23a6_0
  - libsqlite=3.53.3=h0c1763c_0
  - libstdcxx=15.2.0=h934c35e_19
  - libstdcxx-ng=15.2.0=hdf11a46_19
  - libuuid=2.42.2=h5347b49_0
  - libxcrypt=4.4.36=hd590300_1
  - libzlib=1.3.2=h25fd6f3_2
  - ncurses=6.6=hdb14827_0
  - numpy=1.26.4=py39h474f0d3_0
  - openssl=3.6.3=h35e630c_0
  - pandas=1.5.3=py39h2ad29b5_1
  - pip=25.2=pyh8b19718_0
  - python=3.9.23=hc30ae73_0_cpython
  - python-dateutil=2.9.0.post0=pyhe01879c_2
  - python_abi=3.9=8_cp39
  - pytz=2025.2=pyhd8ed1ab_0
  - readline=8.3=h853b02a_0
  - setuptools=80.9.0=pyhff2d567_0
  - six=1.17.0=pyhe01879c_1
  - tk=8.6.13=noxft_h366c992_103
  - tzdata=2025c=hc9c84f9_1
  - wheel=0.45.1=pyhd8ed1ab_1
  - zstd=1.5.7=hb78ec9c_6
  - pip:
      - acres==0.5.0
      - antlr4-python3-runtime==4.9.3
      - bids-validator==1.14.7.post0
      - bidsschematools==1.2.1
      - certifi==2026.6.17
      - charset-normalizer==3.4.9
      - ci-info==0.4.0
      - click==8.1.8
      - docopt==0.6.2
      - etelemetry==0.3.1
      - filelock==3.19.1
      - formulaic==1.2.2
      - frozendict==2.4.7
      - fsspec==2025.10.0
      - greenlet==3.2.5
      - hydra-core==1.3.4
      - idna==3.18
      - importlib-resources==6.5.2
      - interface-meta==1.3.0
      - isodate==0.7.2
      - looseversion==1.3.0
      - narwhals==2.21.0
      - networkx==2.8.7
      - nibabel==5.3.3
      - nipype==1.10.0
      - num2words==0.5.14
      - omegaconf==2.3.1
      - packaging==26.2
      - pathlib-abc==0.5.2
      - prov==2.2.0
      - puremagic==1.30
      - pybids==0.20.0
      - pydot==4.0.1
      - pyparsing==3.3.2
      - pyyaml==6.0.3
      - rdflib==7.6.0
      - requests==2.32.5
      - scipy==1.13.1
      - simplejson==4.1.1
      - sqlalchemy==2.0.51
      - traits==7.1.0
      - typing-extensions==4.16.0
      - universal-pathlib==0.3.10
      - urllib3==2.6.3
      - wrapt==2.2.2
      - zipp==3.23.1
```