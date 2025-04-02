# Getting Started / Installation

> [!WARNING]  
> If you are **NOT** from AK Ebersberger, please refer to this [page](02_2-Usage-General), as this page makes assumptions about already-installed programs and dependencies.

## Step 1: Activate the Nextflow Conplex environment
If you not have set up conplex yet, please refer to the internal doku wiki in "HowTo Computer/Conplex"


```bash
conplex load nextflow latest
```
You can also use your own conda environments, however they will require the following dependencies `nextflow` and the `nf-core` to be installed
| Tool         | Required Version |
|--------------|------------------|
| `nextflow`   | >=24.10.5        | 
| `nf-core`    | >=3.2.0        | 

## Step 3: Quick Test Run

Create a SLURM script `test_spice_library.sh` like this:
(don't forget to adjust the paths!)

```bash
#!/bin/bash
#SBATCH --job-name=spice_library_test           
#SBATCH --account=praktikant
#SBATCH --output=spice_nf_%j.out               
#SBATCH --error=spice_nf_%j.err                
#SBATCH --partition=all              
#SBATCH --cpus-per-task=1             
#SBATCH --mem-per-cpu=2Gb             

nextflow run https://github.com/felixhaidle/spice-nf.git \
   -r main \
   -profile test,AKE \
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
#SBATCH --job-name=spice_library_pipeline           
#SBATCH --account=praktikant
#SBATCH --output=spice_nf_%j.out               
#SBATCH --error=spice_nf_%j.err                
#SBATCH --partition=all              
#SBATCH --cpus-per-task=1             
#SBATCH --mem-per-cpu=2Gb             

nextflow run https://github.com/felixhaidle/spice-nf.git \
   -profile AKE \
   --outdir <OUTDIR> \
   --species <SPECIES> \
   --release <RELEASE>
```

These are the minimal required parameters. A full list of available parameters can be found [here](03-Configuration-and-Parameters).

If you plan to set multiple additional parameters, it's recommended to place them into a `parameters.json` file and provide it to the pipeline using the `--params-file` option. 



You can also run:

```bash
nf-core pipelines launch [/PATH/TO/]BIONF/spice_library_pipeline
```

to access an interactive web interface for setting parameters. However, in most cases, specifying only the `--species` and `--release` parameters is sufficient.