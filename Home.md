# Overview

Welcome to the **BIONF/spice_library_pipeline** documentation wiki!

## Introduction
The **BIONF/spice_library_pipeline** pipeline creates comprehensive annotation libraries for transcriptomes, facilitating detailed analysis of functional annotation scores (FAS) for species-specific transcript datasets.

## What this pipeline does
- Downloads and prepares reference sequences and annotation files.
- Creates structured and annotated libraries from species-specific transcriptomes.
- Performs extensive Functional Annotation Scoring (FAS).

## Input Data
- Species identifiers and genome release numbers.
- Reference annotation files and genomic sequences (FASTA, GTF).

## Output Data
- Annotated libraries with functional annotation scores.
- Structured output directories including detailed annotation results.

## Dependencies
- Nextflow
- Docker or Singularity
- Conda (for environment management)
- SLURM (recommended for job scheduling)

## Quick Links
- [Usage](02_0-Usage)
- [Configuration & Parameters](03-Configuration-and-Parameters)
- [Pipeline Workflow](04-Pipeline-Workflow)
- [Repository Structure](05-Repository-Structure)
- [Troubleshooting & FAQs](08-Troubleshooting-and-FAQs)
- [Contributing](06-Contributing)
- [Citation & References](07-Citation-and-References)