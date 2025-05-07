# Pipeline Workflow / Architecture

## Workflow Diagram

Below is a diagram representing the overall workflow of the pipeline, showcasing the processes that are inside the pipeline:


```mermaid
flowchart TB
    %% Parameters %%
    subgraph PARAMETERS
    species[species]
    anno_tools[anno_tools]
    fas_partitions[fas_partitions]
    outdir[outdir]
    end

    anno_tools --> TOOLS
    species --> SEQUENCES
    species --> METADATA
    fas_partitions --> SEED_PARALLELIZATION
    outdir --> library


    %% Processes %%
    subgraph PREPARATION
        SEQUENCES[SEQUENCES]
        METADATA[METADATA]
        TOOLS[TOOLS]
    end

    subgraph LIBRARY INITIALIZATION
        LIBRARY_INITIALIZATION[LIBRARY_INITIALIZATION]
    end 

    subgraph FAS ANNOTATION
        FAS_ANNOTATION[FAS_ANNOTATION]
        LIBRARY_RESTRUCTURE[LIBRARY_RESTRUCTURE]
    end

    subgraph FAS SCORING
        COMPLEXITY[COMPLEXITY]
        SEED_PARALLELIZATION[SEED_PARALLELIZATION]
        FAS_SCORING[FAS_SCORING]
        CONCAT_PROTEIN_PAIRS[CONCAT_PROTEIN_PAIRS]
        CONCAT_GENES[CONCAT_GENES] 
    end

    %% Outputs %%
    subgraph OUTPUTS
        library[spice_library]
    end

    %% Connections %%


    SEQUENCES --> LIBRARY_INITIALIZATION
    METADATA --> LIBRARY_INITIALIZATION
    TOOLS --> LIBRARY_INITIALIZATION
 
    LIBRARY_INITIALIZATION --> FAS_ANNOTATION

    FAS_ANNOTATION --> COMPLEXITY
    FAS_ANNOTATION --> LIBRARY_RESTRUCTURE

    COMPLEXITY --> SEED_PARALLELIZATION
    LIBRARY_RESTRUCTURE --> SEED_PARALLELIZATION


    SEED_PARALLELIZATION --> FAS_SCORING
    FAS_SCORING --> CONCAT_PROTEIN_PAIRS

    CONCAT_PROTEIN_PAIRS --> CONCAT_GENES

    CONCAT_GENES --> library
```

## Process Details

### SEQUENCES
- **Input:** `species`, `release`
- **Description:** Downloads protein sequences and annotation files based on specified species and release parameters if no `.gtf` and `.fasta` files have been provided to the pipeline via the corresponding parameters.
- **Python Code:** `sequences.py`

### METADATA
- **Input:** `species`
- **Description:** Fetches relevant metadata (e.g. taxonomy_id) for the specified species. Is only executed when a custom `.gtf` and `.fasta` are provided. Can be skipped with the parameter `--is_ensembl`, which will avoid API connection to ENSEMBL. In this case the provided species name is used for the library name and the taxonomy id can be provided with the parameter `--taxonomy_id`
- **Python Code:** `fetch_metadata.py`

### TOOLS
- **Input:** `anno_tools`
- **Description:** Filters and prepares the annotation tools required for downstream analysis if the parameter `tools_to_remove` has been specified. Tools listed here will **not** be used.
- **Python Code:** `update_annoTools.py`

### LIBRARY_INITIALIZATION
- **Description:** Initializes the library folder strucutre and unpacks proteins from the `fasta` file and filters them based on length and annotations from the `gtf` file.  
- **Python Code:** `create_library.py`, `filter_library.py`, `finish_setup.py`  
  > _Note: The code was split into multiple files for better readability and maintenance, diverging intentionally from nf-core norms._

### FAS_ANNOTATION
- **Description:** Annotates the sequences using the selected annotation tools. Additional arguments can be provided using the relevant [parameters](03-Configuration-and-Parameters#fasdoanno-options).


### LIBRARY_RESTRUCTURE
- **Description:** Organizes and restructures annotated sequences for optimal downstream processing. Identifies important domains by checking whether they are present across all transcripts of a gene. Domains not present in all transcripts are flagged as important due to potential functional differences from alternative splicing.
- **Python Code:** `get_domain_importance.py`, `restructure_anno.py`

### COMPLEXITY
- **Description:** Assesses the number of paths per peptide per gene and scores each gene based on transcript count and complexity. Higher scoring genes, which are more computationally intensive, are prioritized earlier in processing.
- **Python Code:** `sort_genes_by_complexity.py`

### SEED_PARALLELIZATION
- **Input:** `fas_partitions`
- **Description:** Splits the protein pairs that need to be scored into partitions to enable parallelized scoring. Uses the linearized fas annotation complexity to balance workloads.
- **Python Code:** `partition_pairs.py`

### FAS_SCORING
- **Description:** Computes all pairwise feature architecture similarity (FAS) scores between transcripts of each gene. Additional options can be controlled using [these parameters](03-Configuration-and-Parameters#fasrun-options).
- **Python Code:** `FASResultHandler.py`

### CONCAT_PROTEIN_PAIRS
- **Description:** Aggregates FAS scores between individual protein pairs to gene-level summaries.
- **Python Code:** `merge_protein_pair_scores.py`

### CONCAT_GENES
- **Input:** outdir
- **Description:** Combines scored results into the final output library stored at the specified output location.
- **Python Code:** is located in `FASResultHandler.py` and `parse_domain_out.py`

