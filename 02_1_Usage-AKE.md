# Getting Started / Installation

> [!WARNING]  
> If you are **NOT** from AK Ebersberger, please refer to this [page](02_2_Usage-General.md), as this page makes assumptions about already-installed programs and dependencies.

## Step 1: Clone the Repository

```bash
git clone git@github.com:felixhaidle/spice-nf.git
```

## Step 2: Activate the Nextflow Conplex environment



## Step 3: Quick Test Run

Run the following basic test command to verify your installation:


```bash
nextflow run [/PATH/TO/]BIONF/spice_library_pipeline \
   -profile test \
   -c "[/PATH/TO/]BIONF/spice_library_pipeline/conf/AKE.config" \
   --outdir <OUTDIR>
```

Alternatively, create a SLURM script `test_spice_library.sh` like this:

```bash
#!/bin/bash
#SBATCH --job-name=spice_library_test           
#SBATCH --account=praktikant
#SBATCH --output=spice_nf_%j.out               
#SBATCH --error=spice_nf_%j.err                
#SBATCH --partition=all              
#SBATCH --cpus-per-task=1             
#SBATCH --mem-per-cpu=2Gb             

nextflow run [/PATH/TO/]BIONF/spice_library_pipeline \
   -profile test \
   -c "[/PATH/TO/]BIONF/spice_library_pipeline/conf/AKE.config" \
   --outdir <OUTDIR>
```

Make sure the script is executable:

```bash
chmod +x test_spice_library.sh
```

Then run it using:

```bash
sbatch test_spice_library.sh
```


## Step 4: Run the Pipeline for a Full Transcriptome

Before creating a new library (which requires significant computational resources and time), verify that the library you intend to use does not already exist. Most libraries are stored in:


```bash
/share/gluster/spice/
```

If you confirm that an existing library cannot be reused, create another SLURM script:

```bash
#!/bin/bash
#SBATCH --job-name=spice_library_test           
#SBATCH --account=praktikant
#SBATCH --output=spice_nf_%j.out               
#SBATCH --error=spice_nf_%j.err                
#SBATCH --partition=all              
#SBATCH --cpus-per-task=1             
#SBATCH --mem-per-cpu=2Gb             

nextflow run [/PATH/TO/]BIONF/spice_library_pipeline \
   -c "[/PATH/TO/]BIONF/spice_library_pipeline/conf/AKE.config" \
   --outdir <OUTDIR> \
   --species [SPECIES] \
   --release [RELEASE]
```

These are the minimal required parameters. A full list of available parameters can be found [here](03_Configuration-and-Parameters.md).

If you plan to set multiple additional parameters, it's recommended to place them into a `parameters.json` file and provide it to the pipeline using the `--params-file` option. You can also run:

```bash
nf-core pipelines launch [/PATH/TO/]BIONF/spice_library_pipeline
```
to access an interactive web interface for setting parameters (requires `nf-core`). However, in most cases, specifying only the `--species` and `--release` parameters is sufficient.