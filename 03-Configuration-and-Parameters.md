# Configuration & Parameters
> [!WARNING]
> Please provide pipeline parameters via the CLI or the Nextflow `-params-file` option.
> Custom config files (via the `-c` option) can be used for configuration **except for parameters**; see [docs](https://nf-co.re/docs/usage/getting_started/configuration#custom-configuration-files).

## How to Configure

To configure pipeline execution, resource allocation, and other settings, create a `.config` file as explained in the [Nextflow documentation](https://www.nextflow.io/docs/latest/config.html), then provide it to the pipeline using the `-c` parameter.

Most processes in this pipeline utilize common Nextflow resource labels. However, the process `FAS_SCORING` uses a custom label named `fas_scoring`. This custom label is necessary because the FAS scoring step is single-threaded and does not require much memory, but it is computationally intensive and takes a substantial amount of runtime.

At the time of writing, the approximate runtime for the FAS scoring step on a human transcriptome is roughly **8 days**, primarily due to the exceptionally large protein TTN, which accumulates a significant number of feature annotations. Therefore, applying the standard Nextflow resource labels would not provide sufficient runtime.

Please keep this in mind when defining your pipeline configurations. It is also highly recommended to utilize a job scheduler or executor, such as **SLURM**, for running this pipeline, as long-running jobs can benefit significantly from robust resource management and execution monitoring.


## Parameter Overview

### Input/output options

Define where the pipeline should find input data and save output data.

| Parameter | Description | Type | Default | Required |
|-----------|-----------|-----------|-----------|-----------|
| `outdir` | The output directory where the results will be saved. You have to use absolute paths to storage on Cloud infrastructure. | `string` | results | True |
| `species` | Species name as available on Ensembl, in lowercase (e.g., 'homo_sapiens', 'mus_musculus'). <details><summary>Help</summary><small>Provide the species name in Ensembl format. Must be lowercase with underscores. Example: 'homo_sapiens' for human or 'mus_musculus' for mouse.</small></details>| `string` |  | True |
| `release` | Ensembl genome release version (e.g., 113). Default will automatically retrieve the latest release from the appropriate Ensembl server. <details><summary>Help</summary><small>If null, the latest release will be fetched automatically. Note: Ensembl and Ensembl Genomes (Plants, Fungi, Metazoa) use different release numbers. Please refer to the Ensembl FTP or REST API for the correct version.</small></details>| `number` | -1 |  |
| `anno_tools` | Path to the directory containing annotation tool files. <details><summary>Help</summary><small>Specify the path to the directory where the annotation tool files are stored. Each file in the directory should describe a tool (e.g., ToolName:ToolVersion).</small></details>| `string` |  | True |
| `annotation_gtf` | Path to the GTF annotation file. <details><summary>Help</summary><small>Provide the path to the GTF annotation file if available. This parameter is optional.</small></details>| `string` |  |  |
| `peptide_fasta` | Path to the peptide FASTA file. <details><summary>Help</summary><small>Provide the path to the peptide FASTA file if available. This parameter is optional.</small></details>| `string` |  |  |
| `exclude_anno` | Annotation tools that should NOT be used for the FAS annotation | `string` |  |  |
| `is_ensembl` | Indicates whether the input files originate from an Ensembl species. Disables Ensembl API metadata fetching if set to false. | `boolean` | True |  |
| `fas_partitions` | Number of partitions for the FAS scoring. Fas scoring will be split up into this amount of partitions to reduce the makespan. Make sure that you can run this amount of processes in parallel. Default is 0 (no pre-partitioning, will submit each fas scoring as a sepearte process, not recommended). | `integer` | 0 |  |
| `exclude_genes` | Comma-separated list of gene IDs to exclude from the FAS scoring similarities for this gene will be set to 1 and only a DET expression will be performed. Example: 'gene1,gene2,gene3'. | `string` |  |  |
| `taxonomy_id` | In case "is_ensembl" is set to false, this parameter can be used to set a taxonomy, alternatively a  placeholder will be used | `string` |  |  |

### fas.doAnno options

Optional parameters that can be used to adjust the FAS annotation

| Parameter | Description | Type | Default | Required |
|-----------|-----------|-----------|-----------|-----------|
| `fas_doAnno_eInstance` | E-value cutoff for PFAM/SMART domain instances. Default: 0.01 | `string` |  |  |
| `fas_doAnno_hmmCores` | Number of CPUs dedicated to HMMER-based domain search (Pfam/SMART) | `string` |  |  |
| `fas_doAnno_eFlps` | E-value cutoff for fLPS domain annotation. Default: 1e-7 | `string` |  |  |
| `fas_doAnno_org` | Organism type used for SignalP annotation | `string` |  |  |
| `fas_doAnno_eFeature` | E-value cutoff for PFAM/SMART domains in annotation. Default: 0.001 | `string` |  |  |

### fas.run options

Optional parameters to adjust the FAS scoring

| Parameter | Description | Type | Default | Required |
|-----------|-----------|-----------|-----------|-----------|
| `fas_run_eInstance` | E-value cutoff for domain instances in FAS scoring. Default: 0.01 | `string` |  |  |
| `fas_run_eFlps` | E-value cutoff for fLPS in FAS scoring. Default: 1e-7 | `string` |  |  |
| `fas_run_eFeature` | E-value cutoff for PFAM/SMART domains in FAS scoring. Default: 0.001 | `string` |  |  |
| `fas_run_org` | Organism type used during SignalP-based scoring | `string` |  |  |
| `fas_run_weight_correction` | Weighting function for feature frequencies in scoring | `string` |  |  |
| `fas_run_ref_proteome` | Path to reference proteome used for weighting features | `string` |  |  |
| `fas_run_priority_threshold` | Threshold to activate priority mode for dense feature architectures. Default: 30 | `string` |  |  |
| `fas_run_max_cardinality` | Maximum number of feature paths allowed before triggering fallback strategies. Default: 500 | `string` |  |  |
| `fas_run_score_weights` | Three space-separated floats defining weights for MS, CS, and PS scores. Example: '0.7 0.0 0.3' | `string` |  |  |
| `fas_run_paths_limit` | Path complexity limit (as 10^n). Default: 0 (no limit) | `string` |  |  |
| `fas_run_max_overlap_percentage` | Maximum percentage overlap allowed between features. Default: 0.4 | `string` |  |  |

### Generic options

Less common options for the pipeline, typically set in a config file.

| Parameter | Description | Type | Default | Required |
|-----------|-----------|-----------|-----------|-----------|
| `version` | Display version and exit. | `boolean` |  |  |
| `publish_dir_mode` | Method used to save pipeline results to output directory. <details><summary>Help</summary><small>The Nextflow `publishDir` option specifies which intermediate files should be saved to the output directory. This option tells the pipeline what method should be used to move these files. See [Nextflow docs](https://www.nextflow.io/docs/latest/process.html#publishdir) for details.</small></details>| `string` | copy |  |
| `monochrome_logs` | Do not use coloured log outputs. | `boolean` |  |  |
| `validate_params` | Boolean whether to validate parameters against the schema at runtime | `boolean` | True |  |
| `pipelines_testdata_base_path` | Base URL or local path to location of pipeline test dataset files | `string` | https://raw.githubusercontent.com/nf-core/test-datasets/ |  |
| `trace_report_suffix` | Suffix to add to the trace report filename. Default is the date and time in the format yyyy-MM-dd_HH-mm-ss. | `string` |  |  |

### Institutional config options

Parameters used to describe centralised config profiles. These should not be edited.

| Parameter | Description | Type | Default | Required |
|-----------|-----------|-----------|-----------|-----------|
| `custom_config_version` | Git commit id for Institutional configs. | `string` | master |  |
| `custom_config_base` | Base directory for Institutional configs. <details><summary>Help</summary><small>If you're running offline, Nextflow will not be able to fetch the institutional config files from the internet. If you don't need them, then this is not a problem. If you do need them, you should download the files from the repo and tell Nextflow where to find them with this parameter.</small></details>| `string` | https://raw.githubusercontent.com/nf-core/configs/master |  |
| `config_profile_name` | Institutional config name. | `string` |  |  |
| `config_profile_description` | Institutional config description. | `string` |  |  |
| `config_profile_contact` | Institutional config contact information. | `string` |  |  |
| `config_profile_url` | Institutional config URL link. | `string` |  |  |

### Other parameters

| Parameter | Description | Type | Default | Required |
|-----------|-----------|-----------|-----------|-----------|
| `input` | Not used in this pipeline | `string` |  |  |
