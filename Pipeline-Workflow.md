# Pipeline Workflow / Architecture

## Workflow Diagram

Below is a detailed diagram representing the overall workflow of the pipeline:

<!-- Paste your Mermaid diagram here -->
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
- **Description:** Downloads genomic sequences and annotations based on specified species and release parameters.

### TOOLS
- **Input:** `anno_tools`, `tools_to_remove`
- **Description:** Filters and prepares the annotation tools required for downstream analysis.

### LIBRARY_INITIALIZATION
- **Input:** `species`, `release`
- **Description:** Initializes the primary library structure using species-specific information and annotations.

### FAS_ANNOTATION
- **Description:** Annotates the sequences using previously selected annotation tools.

### LIBRARY_RESTRUCTURE
- **Description:** Organizes and restructures annotated sequences for optimal downstream processing.

### FAS_SCORING
- **Description:** Scores annotated sequences to quantify their biological relevance or quality.

### CONCAT_FAS_SCORES
- **Input:** `outdir`
- **Description:** Combines scored results into the final output library stored at the specified output location.
