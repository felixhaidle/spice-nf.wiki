# Pipeline Workflow / Architecture

## Workflow Diagram

Below is a diagram representing the overall workflow of the pipeline:


```mermaid
flowchart TB
    %% Parameters %%
    subgraph PARAMETERS
        species[species]
        release[release]
        tools_to_remove[tools_to_remove]
        anno_tools[anno_tools]
        outdir[outdir]
    end

    %% Processes %%
    subgraph PIPELINE
        SEQUENCES[SEQUENCES]
        TOOLS[TOOLS]
        LIBRARY_INITIALIZATION[LIBRARY_INITIALIZATION]
        FAS_ANNOTATION[FAS_ANNOTATION]
        LIBRARY_RESTRUCTURE[LIBRARY_RESTRUCTURE]
        FAS_SCORING[FAS_SCORING]
        CONCAT_FAS_SCORES[CONCAT_FAS_SCORES]
    end

    %% Outputs %%
    subgraph OUTPUTS
        library[library]
    end

    %% Connections %%
    species --> SEQUENCES
    release --> SEQUENCES
    SEQUENCES --> LIBRARY_INITIALIZATION

    species --> LIBRARY_INITIALIZATION
    release --> LIBRARY_INITIALIZATION

    tools_to_remove --> TOOLS
    anno_tools --> TOOLS

    TOOLS --> LIBRARY_INITIALIZATION
    TOOLS --> FAS_ANNOTATION

    LIBRARY_INITIALIZATION --> FAS_ANNOTATION
    FAS_ANNOTATION --> LIBRARY_RESTRUCTURE
    LIBRARY_RESTRUCTURE --> FAS_SCORING
    LIBRARY_RESTRUCTURE --> CONCAT_FAS_SCORES

    FAS_SCORING --> CONCAT_FAS_SCORES
    outdir --> CONCAT_FAS_SCORES

    CONCAT_FAS_SCORES --> library

```

## Process Details

### SEQUENCES
- **Input:** `species`, `release`
- **Description:** Downloads genomic sequences and annotations based on specified species and release parameters if no .gtf and .fasta file have been provided to the pipeline via the corresponding parameters.
- **Python Code:** is located in `sequences.py`

### TOOLS
- **Input:** `anno_tools`, `tools_to_remove`
- **Description:** Filters and prepares the annotation tools required for downstream analysis if the parameter tools_to_remove has been specified. By doing so the provided annotation tool(s) will **NOT** be used for annotation.
- **Python Code:** is located in `update_annoTools.py`. 

### LIBRARY_INITIALIZATION
- **Input:** `species`, `release`
- **Description:** Initializes the primary library structure using species-specific information and annotations, fetches metadata from ensembl.
- **Python Code:** is located in `create_library.py`,`filter_library.py` and `finish_setup.py`. please note that I chose to split up the code into 3 files to make it easier to read and modify. While this is not up to nf-core standards I think it is better this way (and this pipeline is not part of nf-core).

### FAS_ANNOTATION
- **Description:** Annotates the sequences using the selected annotation tools. This code originates from FAS. Additional arguments can be provided by setting the [corresponding parameters](03-Configuration-and-Parameters#fasdoanno-options)

### LIBRARY_RESTRUCTURE
- **Description:** Organizes and restructures annotated sequences for optimal downstream processing. Also identifies important domains by assessing wether they are present in all of a genes transcripts. If not all transcripts share a domain it is marked as important, because alternative splicing here leads to a change in function
- **Python Code:** is located in `get_domain_importance.py` and `restructure_anno.py`

### FAS_SCORING
- **Description:** Calculates all pairiwse feature architecture similarity scores for all transcripts in a gene. Additional arguments for scoring can be provided by setting the [corresponding parameters](03-Configuration-and-Parameters#fasrun-options)
- **Python Code:** is located in `FASResultHandler.py`


### CONCAT_FAS_SCORES
- **Input:** `outdir`
- **Description:** Combines scored results into the final output library stored at the specified output location.
- **Python Code:** is located in `FASResultHandler.py` and `parse_domain_out.py`
