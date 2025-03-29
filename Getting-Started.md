# Getting Started / Installation

## Step 1: Clone the Repository

This pipeline is not available as part of nf-core hence you need to clone this repository.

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

## Step 4: Run the Pipeline for a full transcriptome
Please refer to the instructions on the [Usage](Usage) page.

