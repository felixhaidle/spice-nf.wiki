# Repository Structure

Here's a description of the repository layout:

```bash
repo_root/  
├── assets/            # Data assets, sample sheets, schemas, and test datasets  
├── bin/               # Python scripts and helper utilities for pipeline processes  
├── conf/              # Configuration files for pipeline execution  
├── docs/              # Additional documentation and usage guides  
├── modules/           # Nextflow modules implementing specific pipeline steps  
├── subworkflows/      # Reusable workflow segments (local and nf-core)  
├── tools/             # External tools, scripts, and utility packages  
├── workflows/         # Main workflow definitions and pipeline scripts  
├── main.nf            # Primary Nextflow pipeline script (entry point)  
├── nextflow.config    # Default pipeline configuration  
├── environment.yml    # Conda environment specification  
├── LICENSE            # Licensing information  
├── README.md          # Project overview and instructions  
└── CITATIONS.md       # Citation information for pipeline and tools
```

## Folder Descriptions
Clearly describe each folder and file briefly here.

### assets/

Contains data schemas, Ensembl ID prefixes, and test data (FASTA, GTF files).

```bash
assets/
├── ensembl_stable_id_prefixes.json
├── environment.yml
├── samplesheet.csv
├── schema_input.json
└── test_files/
    ├── subset_chr22.fasta
    └── subset_chr22.gtf
```

## bin/

Python scripts performing key pipeline tasks (library creation, data parsing, sequence management).

```bash
bin/
├── Classes/             # Python classes and APIs for data handling
├── create_library.py
├── filter_library.py
├── finish_setup.py
├── FASResultHandler.py
├── get_domain_importance.py
├── parse_domain_out.py
├── restructure_anno.py
└── sequences.py
```

### conf/
Pipeline configuration files, including default and test execution profiles.

```bash
conf/
├── AKE.config
├── base.config
├── modules.config
└── test.config
```

### docs/

Additional pipeline documentation, including detailed parameter explanations and usage guidelines.

```bash
docs/
├── output.md
├── parameters.md
├── README.md
└── usage.md
```

### modules/

Nextflow modules that implement specific pipeline functions.

```bash
modules/
└── local/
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

### subworkflows/

Reusable workflow components and scripts from local and community sources (nf-core).

```bash
subworkflows/
├── local/
│   └── utils_nfcore_spice_library_pipeline_pipeline/
│       └── main.nf
└── nf-core/
    ├── utils_nextflow_pipeline/
    ├── utils_nfcore_pipeline/
    └── utils_nfschema_plugin/
```

### tools/

External scripts and utilities, including the SPICE toolkit and comparison scripts.

```bash
tools/
├── compare_libraries/
│   └── compare_libraries.py
├── SPICE/
│   ├── spice_library.py
│   ├── spice_novel.py
│   └── spice_result.py
└── spice_library_scripts/
    ├── create_library.py
    ├── filter_library.py
    ├── finish_setup.py
    └── sequences.py
```

### workflows/


Primary Nextflow workflow definitions.

```bash
workflows/
└── spice_library_pipeline.nf
```
