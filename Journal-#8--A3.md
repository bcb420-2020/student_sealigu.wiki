Journal #8 -A3

### Table of Contents
- [Objective](#Objectives)
- [Progress](#Progress)
- [Conclusion](#Conclusion)
- [Notes & Reference](#Notes&Reference)
- Date: March 31, 2020

### Objectives
Take the ranked gene list from assignment 2 and perform non-threshold pathway analysis. Then summarize the results using GSEA and Cytoscape enrichment map.

### Progress
#### GSEA
1. The gene ranked lists were created from A2.
2. Load the rank file GSE41816_rank_genes.rnk and Bader lab human_GOPB_AllPathways_no_GO_iea_March_01_2020_symbol.gmt and run the preranked with permutation = 1000, no collapse, max = 200, min = 15.
3. Save the results into data folder as full_genes.GseaPreranked.1585162663644.
4. Navigate to the index.html from the GSEA result folder.
* POS top term:  
1. REGULATION OF BLOOD COAGULATION%GOBP%GO:0030193
2. size: 71; ES: 0.83; NES: 1.96; NOM p-val: 0.000; FDR q-val: 0.000; FWER p-val: 0.000;
* NEG top term:
1. OXIDATIVE STRESS INDUCED SENESCENCE%REACTOME%R-HSA-2559580.3
2. size: 105; ES: -0.72; NES:-1.95; NOM p-val: 0.000; FDR q-val: 0.014; FWER p-val: 0.015;
  
#### Cytoscape
1. Create an enrichment map by Cytoscape, import the GSEA results into Cytoscape, FDR set to 0.01.
2. There are 9 nodes and 9 edges in the resulting map.
3. Use app -> auto annotate defining the clusters.
4. Add legends. 

#### Post Analysis
1. Find out the dark matters for the enrichment map results.
2. Many genes do not pass the threshold.

### Conclusion

### Notes & Reference
1. D. Merico, R. Isserlin, O. Stueker, A. Emili, and G. D. Bader, "Enrichment Map: A Network-Based Method for Gene-Set Enrichment Visualization and Interpretation," PLoS ONE, vol. 5, no. 11, p. e13984, Nov. 2010, doi: 10.1371/journal.pone.0013984.

2. J. Reimand et al., "Pathway enrichment analysis and visualization of omics data using g:Profiler, GSEA, Cytoscape and EnrichmentMap," Nat Protoc, vol. 14, no. 2, pp. 482-517, Feb. 2019, doi: 10.1038/s41596-018-0103-9.

3. A. Subramanian et al., "Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles," Proceedings of the National Academy of Sciences, vol. 102, no. 43, pp. 15545-15550, Oct. 2005, doi: 10.1073/pnas.0506580102.
