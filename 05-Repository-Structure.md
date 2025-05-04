# Repository Structure

> **Note:** This pipeline was initially generated using the `nf-core pipelines create` command, which provides a standardized template and layout for Nextflow pipelines.  
> For an overview of the standard nf-core pipeline structure, see the official documentation:  
> [nf-core Pipeline File Structure](https://nf-co.re/docs/contributing/pipelines/pipeline_file_structure)  
>   
> ⚠️ However, this is **not** an official nf-core pipeline, so there may be structural differences.  
> I've provided additional explanations and clarifications throughout this page that are specific to this pipeline.

```bash
repo_root/  
├── assets/            # Data assets, test files, and comparison scripts  
├── bin/               # Python scripts and helper utilities for pipeline processes  
├── conf/              # Configuration files for pipeline execution  
├── docs/              # Additional documentation and usage guides  
├── modules/           # Nextflow modules implementing specific pipeline steps  
├── subworkflows/      # Reusable workflow segments (local and nf-core)  
├── workflows/         # Main workflow definitions and pipeline scripts  
├── .github/           # GitHub-specific metadata and templates  
├── .vscode/           # Editor configuration for VSCode  
├── .pre-commit-config.yaml  # Pre-commit hook configuration  
├── .editorconfig      # Editor settings to maintain consistent coding styles  
├── .gitattributes     # Git attributes configuration  
├── .gitignore         # Git ignore file  
├── .nf-core.yml       # nf-core metadata configuration  
├── .prettierignore    # Prettier ignore rules  
├── .prettierrc.yml    # Prettier formatting configuration  
├── CHANGELOG.md       # Project changelog  
├── CITATIONS.md       # Citation information for pipeline and tools  
├── LICENSE            # Licensing information  
├── README.md          # Project overview and instructions  
├── environment.yml    # Conda environment specification  
├── main.nf            # Primary Nextflow pipeline script (entry point)  
├── modules.json       # nf-core modules manifest  
├── nextflow.config    # Default pipeline configuration  
├── nextflow_schema.json # JSON schema for parameter validation  
```

further links:

[`.editorconfig`](https://editorconfig.org/) – Editor settings to maintain consistent coding styles.  
[`.gitignore`](https://git-scm.com/docs/gitignore) – Specifies intentionally untracked files to ignore.  
[`.gitattributes`](https://git-scm.com/docs/gitattributes) – Defines attributes for pathnames to control Git features.  
[`.pre-commit-config.yaml`](https://pre-commit.com/) – Hook manager to automate linting/formatting.  
[`.prettierrc.yml`](https://prettier.io/docs/en/configuration.html) – Configures Prettier's code formatting behavior.  
[`.prettierignore`](https://prettier.io/docs/en/ignore.html) – Files and directories ignored by Prettier.  
[`.nf-core.yml`](https://nf-co.re/docs/nf-core-tools/pipelines/create) – nf-core project metadata file.

## Folder Descriptions

### assets/
Contains data schemas, test FASTA/GTF files, and comparison scripts.

```bash
assets/
├── compare_libraries/
│   ├── compare_libraries.py  # Script to compare 2 libraries
│   └── readme.md  # Documentation for compare_libraries
├── ensembl_stable_id_prefixes.json  # JSON file containing Ensembl ID prefix data
└── test_files/
    ├── subset_chr22.fasta  # Example FASTA file for testing
    └── subset_chr22.gtf    # Example GTF file for testing
```

Test files were derived from the Ensembl Release 113 human annotation.  
For more information, see the [Ensembl Human Genome page](https://www.ensembl.org/Homo_sapiens/Info/Index).


### bin/
Python scripts performing key pipeline tasks (e.g., domain parsing, filtering, setup).

```bash
bin/
├── Classes/           # Classes used by the python scripts
├── create_library.py  
├── FASResultHandler.py  
├── filter_library.py  
├── finish_setup.py  
├── get_domain_importance.py  
├── parse_domain_out.py  
├── restructure_anno.py  
├── sequences.py  
├── sort_genes_by_complexity.py  
└── update_annoTools.py  
```
The Python scripts used here were adapted from the [SPICE repository](https://github.com/chrisbluemel/SPICE).  
The code contains inline comments to explain its functionality.  
However, since this is not entirely sufficient, further detailed explanations can be found in a protocol, which is available upon request:  
[felix.haidle@uni-frankfurt.de](mailto:felix.haidle@uni-frankfurt.de)


### conf/
Pipeline configuration files, including default and test profiles.

```bash
conf/
├── AKE.config  # Configuration specific for the AKE cluster
├── base.config  # Base configuration used by the pipeline
├── modules.config  # Configuration for module integration
└── test.config  # Configuration used for testing the pipeline
```

### docs/
Pipeline documentation and usage information.

```bash
docs/
├── FAS_hex_identifier.md  # Documentation for interpreting hex IDs used in FAS
├── output.md  # Description of pipeline outputs
├── parameters.md  # Overview of pipeline parameters
├── README.md  # Supplementary project documentation
└── usage.md  # How to use the pipeline step by step
```

### modules/
Nextflow modules that implement specific pipeline functions.

```bash
modules/
└── local/
    ├── complexity/
    │   └── main.nf  
    ├── concat/
    │   └── main.nf  
    ├── fas/
    │   ├── annotation/
    │   │   └── main.nf  
    │   └── scoring/
    │       └── main.nf  
    ├── initialization/
    │   └── main.nf  
    ├── restructure/
    │   └── main.nf  
    ├── sequences/
    │   └── main.nf  
    └── tools/
        └── main.nf  
```
These files contain the corresponding process definitions. A description of each module can be found on the [Pipeline Workflow page](04-Pipeline-Workflow).  
Please note that these modules do not follow nf-core standards, as they are local modules intended solely for use within this pipeline. They perform specific tasks that are only relevant to the SPICE library.


### subworkflows/
Reusable workflow components from local and nf-core sources.

```bash
subworkflows/
├── local/
│   └── utils_nfcore_spice_library_pipeline_pipeline/
│       └── main.nf  # Local reusable workflow module
└── nf-core/
    ├── utils_nfcore_pipeline/      # Utility functions specific to the nf-core pipeline template
    ├── utils_nextflow_pipeline/    # General utility functions for Nextflow pipelines
    └── utils_nfschema_plugin/      # Functions related to nf-core schema validation
```

The specific versions of the nf-core subworkflows used in this pipeline are listed in the `modules.json` file.


### workflows/
Primary Nextflow workflow definitions.

```bash
workflows/
└── spice_library_pipeline.nf  # Main workflow pipeline definition
```

### .github/
Metadata, contribution guides, and issue templates for GitHub integration.

```bash
.github/
├── .dockstore.yml  # Dockstore integration metadata
├── CONTRIBUTING.md  # Guidelines for contributing to the project
├── ISSUE_TEMPLATE/
│   ├── bug_report.yml  # Template for reporting bugs
│   └── feature_request.yml  # Template for suggesting features
└── PULL_REQUEST_TEMPLATE.md  # Template for GitHub pull requests
```
Learn more about the contetns of this folder here: [github community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)

### .vscode/
Editor-specific settings for VSCode.

```bash
.vscode/
└── settings.json  # VSCode workspace settings
```

[`settings.json`](https://code.visualstudio.com/docs/getstarted/settings)

