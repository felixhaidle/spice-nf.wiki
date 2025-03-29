# Getting Started / Installation

> [!WARNING]
> if you are from AK Ebersberger, please refer to this [Page](02_1-Usage-AKE.md) as most dependencies are already installed on the cluster.

## Step 1: Clone the Repository

This pipeline is not available as part of nf-core, hence you need to clone this repository.

```bash
git clone git@github.com:felixhaidle/spice-nf.git
```

## Step 2: Install Dependencies

### Nextflow

This pipeline was built and is working on nextflow version
* 24.10.1.5930

If you are new to Nextflow and nf-core, please refer to [this page](https://nf-co.re/docs/usage/installation) for instructions on setting up Nextflow. 

### Conda

This pipeline relies on Conda to install dependencies for the required scripts.

plese refer to [Anaconda](https://anaconda.com) for installation. 

### Install Annotation Tools 

SPICE heavily relies on **FAS** to function, as the FAS algorithm estimates transcript (dis)similarities.

FAS itself depends on various annotation tools, which cannot be bundled with this pipeline.
You must first follow the instructions [here](https://github.com/BIONF/FAS) to set it up.

Make sure the following command runs successfully in the environment where you will execute the pipeline (e.g., when submitting a job via SLURM):

```bash
fas.doAnno -i test_annofas.fa -o test_output
```


## Step 3: Quick Test Run
Run the following basic test command to verify your installation:

```bash
nextflow run [/PATH/TO/]BIONF/spice_library_pipeline \
   -profile conda,test \
   --outdir <OUTDIR>
```

## Step 4: Run the Pipeline for a Full Transcriptome


```bash
nextflow run [/PATH/TO/]BIONF/spice_library_pipeline \
   -profile conda \
   --outdir <OUTDIR> \
   --species [SPECIES] \
   --release [RELEASE]
```

These are the minimal required parameters. A full list of available parameters can be found [here](03-Configuration-and-Parameters.md).

If you plan to set multiple additional parameters, it's recommended to place them into a `parameters.json` file and provide it to the pipeline using the `--params-file` option. You can also run:

```bash
nf-core pipelines launch [/PATH/TO/]BIONF/spice_library_pipeline
```

to access an interactive web interface for setting parameters (requires `nf-core`). However, in most cases, specifying only the `--species` and `--release` parameters is sufficient.
