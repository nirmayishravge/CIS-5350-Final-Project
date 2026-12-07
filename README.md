# Melanoma-selective dependencies and drug response (DepMap 26Q3)

BIOM/CIS 5350 Final Project — Nirmayi Shravge

## Question 
What does melanoma need that other cancers don't, and do existing drugs exploit it?
- **Part 1:** Find genes melanoma cell lines depend on more than other cancer lines (DepMap CRISPR), and separate BRAF V600-associated hits from lineage hits. 
- **Part 2:** Match PRISM drugs to those genes, test whether they kill melanoma selectively, and check whether drug response tracks knockout of the target.

## Data

| File | Release | Purpose | Source |
|---|---|---|---|
| CRISPRGeneEffect.csv | DepMap Public 26Q3 | Gene knockout effect scores | [link](https://depmap.org/portal/data_page/?tab=allData&releasename=DepMap%20Public%2026Q3&filename=CRISPRGeneEffect.csv) |
| CRISPRInferredCommonEssentials.csv | DepMap Public 26Q3 | Genes essential in nearly all cell lines, to remove before testing | [link](https://depmap.org/portal/data_page/?tab=allData&releasename=DepMap%20Public%2026Q3&filename=CRISPRInferredCommonEssentials.csv) |
| Model.csv | DepMap Public 26Q3 | Cell line metadata, used to label melanoma lines | [link](https://depmap.org/portal/data_page/?tab=allData&releasename=DepMap%20Public%2026Q3&filename=Model.csv) |
| OmicsSomaticMutations.csv | DepMap Public 26Q3 | Mutations per cell line, used to label BRAF status | [link](https://depmap.org/portal/data_page/?tab=allData&releasename=DepMap%20Public%2026Q3&filename=OmicsSomaticMutations.csv) |
| Repurposing_Public_24Q2_Extended_Primary_Data_Matrix.csv | PRISM Primary Repurposing DepMap Public 24Q2 | Drug response, log2 fold change in viability | [link](https://depmap.org/portal/data_page/?tab=allData&releasename=PRISM%20Primary%20Repurposing%20DepMap%20Public%2024Q2&filename=Repurposing_Public_24Q2_Extended_Primary_Data_Matrix.csv) |
| Repurposing_Public_24Q2_Extended_Primary_Compound_List.csv | PRISM Primary Repurposing DepMap Public 24Q2 | Drug names and targets | [link](https://depmap.org/portal/data_page/?tab=allData&releasename=PRISM%20Primary%20Repurposing%20DepMap%20Public%2024Q2&filename=Repurposing_Public_24Q2_Extended_Primary_Compound_List.csv) | 

PRISM data citation: Corsello et al., Nature Cancer 2020 (doi.org/10.1038/s43018-019-0018-6).

**Data location:** the data files are not in this repository because they are too large for GitHub (up to 642 MB). In CoCalc they are stored in `~/P00_Final_Project_Data/data/`, and the notebook reads them from there. To run elsewhere, download the six files from the links above (keep the original file names) and change the folder path in Sections 1–2 of the notebook. 

## Repository structure 
| Folder/file | Contents |
|---|---|
| `melanoma_depmap_analysis.ipynb` | All analysis code (R), run top to bottom |
| `results/` | Output tables (CSV), created when the notebook runs |
| `figures/` | Output figures (PNG), created when the notebook runs |
| `decisions_log.md` | Analysis decisions and why they were made |
| `CIS 5350 Implementation Plan.pdf` | Implementation plan developed with AI |
| `CIS 5350 Final Project ... - Claude.pdf` (3 files) | AI prompt and chat history |

## How to run 
1. In CoCalc, the data is already in `~/P00_Final_Project_Data/data/`. Elsewhere, download the 6 data files listed above and update the folder path in Sections 1–2.
2. Open `melanoma_depmap_analysis.ipynb` with the kernel set to R (I used CoCalc).
3. Required R packages: `tidyverse`, `clusterProfiler`, `org.Hs.eg.db`. 
4. Run **Kernel → Restart and Run All**. The large CSV files need several GB of RAM. The notebook frees memory before the enrichment step.

## Display item (Figure 1)
The figure in the write-up is produced by the notebook and saved to:
- **Figure 1A** (volcano plot, Section 7): `figures/figure1A_volcano.png`
- **Figure 1B** (drug selectivity vs on-target correlation, Section 12): `figures/figure1B_drugs.png`

## Outputs 
| File | Description |
| :------------------------------------------ | :-------------------------------------------------------- |
| `results/part1_melanoma_vs_other.csv` | Welch t-test for every gene, melanoma vs other cancers |
| `results/part1_hits_braf_annotation.csv` | 35 melanoma-selective hits with BRAF V600 association |
| `results/enrichGO_hits.csv` | GO Biological Process enrichment of the hits |
| `results/part2_matched_drugs.csv` | PRISM drugs whose annotated target is a hit |
| `results/part2_drug_sensitivity.csv` | Drug response, melanoma vs other cancers |
| `results/part2_drug_target_correlation.csv` | Drug response vs target knockout correlation |
| `figures/figure1A_volcano.png` | Figure 1A: melanoma-selective gene dependencies |
| `figures/figure1B_drugs.png` | Figure 1B: drug selectivity vs on-target correlation |

## Key results 
- 35 genes are melanoma-selective dependencies (FDR < 0.05, effect < -0.2). 9 are BRAF V600-associated (MAPK pathway), 25 are lineage/identity candidates (e.g. MITF, TFAP2A), and 1 (RNF145) could not be tested by BRAF status.
- 8 of the 35 hits have drugs in PRISM (86 drug entries). 
- 29 drug-target pairs kill melanoma selectively and track target knockout, all targeting BRAF, MEK1, or ERK2. The lineage dependencies have no matching drugs. 
