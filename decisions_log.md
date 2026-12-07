<span style='font-size:xx-large'>**Decisions Log** </span>

Decision 1: Language and notebook structure 

- Decision: use R (tidyverse) in a single Jupyter notebook on CoCalc then push to GitHub at the end. 
- Why: course taught the needed methods in R (t.test, p.adjust, ggplot, biomaRt)

Decision 2: PRISM data set version 

- Decision: Use PRISM Repurposing Public 24Q2 (DepMap portal) instead of the original 19Q4 Primary Screen.
- Why: It contains the original primary screen data plus more compounds and cell lines. It is hosted on the same portal as my 26Q3 CRISPR data, and is most likely the source of the Context Explorer counts from my proposal (47 melanoma lines with PRISM, 34 with both CRISPR and PRISM), so those numbers should be reproducible. 
- Check: Confirm ~34 melanoma lines with both CRISPR and PRISM in Section 3. 
- Note: Context Explorer uses a two-sided t-test + BH FDR which is the same as my planned method. 

Decision 3: How data files are obtained

- Decision: Download all data files manually from the DepMap portal and upload them to data/ on CoCalc, instead of downloading them with code. 
- Why: The DepMap portal download links are temporary, so code using them would break once links expire. The exact source page for each file is listed in the README so the data can be redownloaded. 

Decision 4: Keep the CRISPR matrix in wide format

- Decision: Keep CRISPRGeneEffect in wide format instead of reshaping it to long format with pivot longer. 
- Why: Long format would have over 25 million rows which is slow and could exceed CoCalc's memory. 

Decision 5: Definition of BRAF Mutant, 

- Decision: Define a cell line as BRAF mutant if it has a BRAF V600 mutation (ProteinChange starting with V600 (e.g. V600E or V600K) in its default sequencing entry (IsDefaultEntryForModel = "Yes"). All other lines are BRAF wild-type.
- Why: V600 is the main BRAF driver mutation in melanoma and is the mutation that BRAF inhibitors target. Hence, only three mutation columns are needed ModelID,
  HugoSymbol, and ProteinChange. 

Decision 6: Definition of the melanoma group

- Decision: Define melanoma as skin lineage melanoma (OncotreeLineage = "Skin" and OncotreePrimaryDisease = "Melanoma"), which includes MEL, SKCM, and ACRM codes. Uveal melanoma and mucosal melanoma of the vulva/vagina as well as non cancerous cell lines and cell lines with missing labels are excluded from both the melanoma and the other cancers group.
- Why: The total matches the Context Explorer count that I used in my proposal and it is more consistent to compare only one type of melanoma. 

Decision 7: Cell lines without mutation data 

- Decision: Lines that do not appear in the mutation file (no default sequencing entry) are labeled BRAF status unknown (NA), not wild-type, and are left out of the BRAF V600 vs wild-type comparison 
- Why: Calling unsequenced lines wild-type would put lines of unknown status into the wild-type group.

Decision 8: Hit thresholds for Part 1 (set before running the tests) 

- Decision: A gene is a melanoma-selective dependency if BH FDR &lt; 0.05 and the difference in mean gene effect (melanoma minus other) is &lt; -0.2. Genes with fewer than 5 measured lines in either group are not tested.
- Why: FDR &lt; 0.05 is the standard cutoff for multiple testing. The -0.2 effect-size cutoff (about 1/5 of a typical essential gene's effect) removes difference that are statistically significant but too small to matter, which is likely with ~1300 lines. Only negative difference are hits, because the question is what melanoma needs more.

Decision 9: Initialize loop results as NA 

- Decision: p_value and diff vectors start as NA instead of 0.
- Why: If the loop stopped partway, untested genes would otherwise have p = 0 and appear as the strongest hits. Starting as NA keeps untested genes visibly missing.

Decision 10: SOX10 removed as positive control

- Decision: Use BRAF and MITF as the Part 1 positive controls and drop SOX10. 
- Why: SOX10 is in the CRISPR matrix but is on DepMap's inferred common-essential list, so it was removed in Section 4 and not tested.

Decision 11: BRAF analysis is limited to the Part 1 hits

- Decision: Test only the 35 Part 1 hits for a difference between BRAF V600-mutant (49 lines) and wild-type (18 lines) melanoma, with BH correction across those 35 genes, instead of re-testing all ~16000 genes. 
- Why: The goal is to explain the Part 1 hits (BRAF-associated vs melanoma identity), not to discover new BRAF-specific genes. Testing 35 genes is simpler and keeps the multiple-testing correction focused on the question

Decision 12: Enrichment with enrichGO

- Decision: GO Biological Process over-representation analysis with enrichGO (clusterProfiler, as in class) on the 35 Part 1 hits, using all 15990 tested genes as the background (universe); keyType SYMBOL, BH correction, adjusted p &lt; 0.05.
- Why: Runs entirely in the notebook, so it is reproducible without a manual website step. A background of tested genes avoids bias from genes that could never be hits (e.g. filtered common essentials). 

Decision 13: Drug matching rules 

- Decision: A drug matches if any of its annotated targets (repurposing_target, split on commas) is one of the 35 Part 1 hits. Entries with no target annotation (2376 of 6790) are excluded. Each drug entry (ID) is kept separately; repeated entries of the same drug are different batches, not different doses (all REP.PRIMARY, 2.5 uM). 

Decision 14: Drug matching result and handling of loose annotations 

- Keep all matched drugs and correct for multiple testing across them, rather than pre-filtering by target annotation.
- Why: Some annotations are loose (e.g. isoprenaline → MAPK1, ascorbic acid → EGLN1). Drugs that do not truly act on the target are not expected to show melanoma-selective killing or correlation with the target's knockout, so the tests themselves separate real from spurious matches. n_targets and MOA are used when interpreting results.

Decision 15: Drug sensitivity test (Section 10)

- Decision: For each matched drug entry, Welch t-test of PRISM log2 fold change in melanoma (47 lines) vs other cancer lines with PRISM data; BH FDR across all matched drug entries. Melanoma-selective = FDR &lt; 0.05 and diff &lt; 0. 
- Why: Same test as Part 1 for consistency. No effect-size cutoff was added because the -0.2 cutoff from Part 1 is on the Chronos scale and does not carry over to log2 fold change; drugs are ranked by diff instead.

Decision 16: Drug-target correlation (Section 11) 

- Decision: For each drug-target pair, Spearman correlation (computed as lm on ranks) between PRISM response and CRISPR gene effect of the target, across all cancer lines with both datasets (melanoma + other). BH FDR across pairs. On-target-consistent = FDR &lt; 0.05 and rho &gt; 0/ 
- Why: If a drug acts through its target, lines that depend more on the gene should be killed more by the drug. Using all lines (not only the 34 melanoma lines) gives more power. lm on ranks was used because it is the class method and equals Spearman's rho.

