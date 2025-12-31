# Alternative Splicing Analysis using SplAdder (RNA-seq)

## Overview

This repository contains a **reproducible pipeline for detecting, quantifying, and comparing alternative splicing (AS) events** from bulk RNA-seq data using **SplAdder**.
The workflow builds **splicing graphs** from aligned RNA-seq reads, identifies multiple classes of splicing events, performs **differential splicing analysis between conditions**, and generates **publication-ready visualizations**.

---

## What this analysis does

* Constructs **splicing graphs** from BAM files
* Detects major classes of alternative splicing events
* Performs **condition-specific differential splicing analysis**
* Generates **gene-level and event-level reports**
* Visualizes splicing patterns for genes of interest

---

## Data requirements

* **Aligned RNA-seq reads:** coordinate-sorted BAM files
* **Annotation:** GTF file (GENCODE recommended)
* **Experimental design:** ≥2 biological replicates per condition

---

## Workflow Summary

1. **Environment setup**

   * Create isolated conda environment
   * Install SplAdder and dependencies

2. **Splicing graph construction**

   * Build gene-level splicing graphs
   * Integrate experimental evidence from RNA-seq

3. **Event detection**

   * Identify six AS event types:

     * Exon skipping
     * Intron retention
     * Alternative 3′ splice sites
     * Alternative 5′ splice sites
     * Mutually exclusive exons
     * Multi-exon skipping

4. **Differential splicing analysis**

   * Compare splicing between conditions
   * Compute statistical significance
   * Generate summary tables

5. **Visualization**

   * Gene-centric splicing visualizations
   * Event-level differential plots

---

## Key Outputs

Located in `spladder_output/`:

* `*.gff3` – Detected splicing events
* `*.hdf5` – Full event information
* `*.txt.gz` – Tabular event summaries
* `testing_<ConditionA>_vs_<ConditionB>/` – Differential splicing results
* PDF plots for gene- and event-level visualization

---

## Example use case

* Identify **condition-specific splicing changes**
* Study **isoform regulation** in development or disease
* Complement **differential gene expression** analysis
* Investigate splicing changes in key regulatory genes (e.g. *Pparg*)

---

## Interpretation notes

* Differential splicing can occur **without changes in gene expression**
* Multiple splicing events may map to the same gene
* Validation may require RT-PCR, long-read sequencing, or proteomics

---

## Dependencies

* Python ≥ 3.9
* SplAdder
* Conda / pip
* BAM files aligned with splice-aware aligner (e.g. STAR, HISAT2)
