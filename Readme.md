# Understanding Biological Functions of NRF1 Targets

## Objective
The objective of this project is to generate strand-aware promoter regions (500 bp upstream of the Transcription Start Site, TSS) from human gene annotation data, scan these regions for the NRF1 transcription factor binding motif (`GCGC..GCGC`), and perform Gene Ontology (GO) enrichment analysis to visualize their biological functions.

---

## Files Included

| File | Description |
|---|---|
| `tss.bed` | Cleaned BED file containing TSS coordinates (Standard Chromosomes Only). |
| `promoters_500.bed` | Final strand-aware 500 bp promoter regions. |
| `promoters_500.fa` | Extracted DNA sequences for the promoter regions. |
| `NRF1_Biological_Functions.png` | Dot Plot visualization of the enriched GO Biological Processes. |

---

## Environment Setup
This pipeline was executed in a Google Colab (Ubuntu/Linux) environment. 

**System Tools:**
```bash
sudo apt-get update -qq
sudo apt-get install bedtools -y
```

**Python Libraries:**
```bash
pip install pandas gseapy matplotlib
```

---

## Input Data

* **Human Genome:** Assembly `hg38.fa` downloaded from the UCSC Genome Browser.
* **Annotation File:** `human_gene_annotation.tsv.gz`
* **Chromosome Sizes:** `hg38.chrom.sizes` fetched directly from UCSC.

---

## Step 1 — Data Cleaning and TSS BED Generation (Python/Pandas)
Due to data type inconsistencies (e.g., chromosomes being parsed as floats like `1.0`) and naming clashes between Ensembl and UCSC (e.g., `MT` vs `M`), the annotation file was processed using Python's `pandas` library to ensure a mathematically flawless BED file.

**Key Processing Steps:**
1.  Forced string interpretation of chromosomes to strip `.0` artifacts.
2.  Mapped mitochondrial chromosome `MT` to UCSC's `M` format.
3.  Mapped strand values (`1` to `+`, all others to `-`).
4.  Filtered exclusively for standard chromosomes (`chr1`-`chr22`, `chrX`, `chrY`, `chrM`).

*Output: `tss.bed`*

---

## Step 2 — Generate 500 bp Promoter Regions & Extract DNA
Promoter regions were extended 500 bp upstream in a strand-aware manner using `bedtools slop`. The `-s` flag ensures proper upstream extension based on the gene's strand direction. 

```bash
# 1. Extend Promoters
bedtools slop -i tss.bed -g hg38.chrom.sizes -l 500 -r 0 -s > promoters_500.bed

# 2. Extract DNA Sequences
bedtools getfasta -fi hg38.fa -bed promoters_500.bed -nameOnly -fo promoters_500.fa
```

*Output: `promoters_500.fa`*

---

## Step 3 — Motif Search & GO Enrichment (Python)
To bypass sequence truncation limitations in legacy tools like `emboss`, a Python regular expression (`re`) script was used to scan the extracted FASTA sequences for the NRF1 recognition sequence: `GCGC..GCGC`.

The resulting unique gene IDs were then passed to the `gseapy` library to perform Gene Ontology (GO) Enrichment against the `GO_Biological_Process_2023` database. 

**Visualization:**
A Dot Plot was generated using `matplotlib` to display the adjusted P-values and combined scores for the top biological pathways associated with the NRF1 targets (e.g., DNA-templated transcription and chromatin organization).

*Output: `NRF1_Biological_Functions.png`*