# Integrative analysis of drug-tolerant persister (DTP) states in HER2-positive breast cancer

Analysis code accompanying the manuscript. All analyses are consolidated in a single,
sectioned notebook: **`DTP_master_analysis.ipynb`**. Each section reproduces one part of
the study and the figures belonging to it.

| Section | Analysis | Figure(s) |
|---|---|---|
| 0 | Environment setup | — |
| 1 | scRNA-seq DTP discovery and signature derivation (GSE156246) | Fig 1 |
| 2 | Pathway enrichment (GSEA) and module scoring | Figs 2–4 |
| 3 | Clinical survival analysis + proportional-hazards test | Fig 5 |
| 4 | Perturbational (LINCS/iLINCS) compound prioritisation | Fig 6 |
| 5 | Spatial transcriptomics + patient-level sensitivity | Fig 7 |

## Running

```bash
pip install -r requirements.txt
jupyter notebook DTP_master_analysis.ipynb   # or open in Google Colab
```

Run Section 0 first, then Section 1. Section 1 downloads GSE156246 from GEO (~1 GB),
derives the DTP signatures to `outputs/signatures/`, and writes `outputs/section1.h5ad`
so that Sections 2–5 can be run later or independently without repeating it.

**No step requires a pre-processed input file.** The pipeline starts from the raw GEO
download. Sections 3 and 5 fetch their own data (cBioPortal; the `almaan/her2st`
repository) and take only the signature files written by Section 1.

Outputs (figures, signatures, tables) are written to `outputs/`.

## Data files in this repository

| File | Content |
|---|---|
| `S7_axis_gene_universe.csv` | 170-gene DTP GO axis universe (Supplementary Table S7) |
| `S8_perturbagen_merged.csv` | 3,648 merged LINCS perturbagens with annotated protein targets and concordance z-scores (Supplementary Table S8) |

## Section 4 inputs

Section 4 runs from the deposited tables `S8_perturbagen_merged.csv` and
`S7_axis_gene_universe.csv` (Supplementary Tables S8 and S7). Set
`USE_DEPOSITED_PERTURBAGENS = False` in the notebook to query iLINCS directly instead.
The GO axis universe is recomputed live from Enrichr's `GO_Biological_Process_2023`
library, with `S7_axis_gene_universe.csv` as the fallback if Enrichr is unreachable.

## Reproducibility

`SEED = 42` is applied to `sc.tl.pca`, `sc.pp.neighbors`, `sc.tl.umap`, `sc.tl.leiden`
and `gp.prerank`.

Package versions are pinned in `requirements.txt`. The clustering reported in the paper
was obtained under **scanpy 1.12.1** with **python-igraph 0.11.8** and
**leidenalg 0.10.2**; the Leiden partition is sensitive to these versions, so they are
pinned exactly.

Key parameters: Leiden resolution 0.5; DTP-enrichment threshold 0.6 (signatures are
identical from 0.6 to 0.8, Supplementary Table S12); differential expression at
log2FC > 0.25 and BH-adjusted p < 0.05 on the 2,000 highly variable gene space; module
scores and the GSEA ranking on the same space; GSEA with 1,000 permutations; Cox models by tertile,
High versus Low, adjusted for age at diagnosis and number of positive lymph nodes, with the
Schoenfeld proportional-hazards test; iLINCS aggregation by maximum concordance z-score
across experimental conditions; GO axis universe from the top 100 GO biological process
terms per signature.

## Data availability (public)

| Dataset | Accession / source |
|---|---|
| Single-cell RNA-seq (BT474, HCC1419) | GEO **GSE156246** (Chang et al., 2022) |
| Spatial transcriptomics (HER2+) | **Zenodo 4751624** / GitHub `almaan/her2st` (Andersson et al., 2021) |
| METABRIC clinical + expression | cBioPortal study `brca_metabric` |
| TCGA breast cohort | cBioPortal / curatedTCGAData |
| Perturbational signatures | iLINCS platform (`findConcordancesSC`) |
