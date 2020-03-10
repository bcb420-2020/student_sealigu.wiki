Journal #7 - GSEA Practice

### Table of Contents
- [Objective](#Objectives)
- [Progress](#Progress)
- [Conclusion](#Conclusion)
- [Notes & Reference](#Notes&Reference)
- Date: March 10. 2020

### Objectives
Perform GSEA preranked analysis by given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes. 

### Progress
Answer the following questions:  
#### 1. Explain the reasons for using each of the above parameters.
* geneset size: set from 15 to 200. Make sure the geneset has enough data but not too board.
* Only focus on the genes that related to the biological process.

#### 2. What is the top gene set returned for the Mesenchymal sub type? 
* Mesenchymal: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION

#### 3. What is the top gene set returned for the Immunoreactive subtype? 
* Immunoreactive: HALLMARK_INTERFERON_ALPHA_RESPONSE
  
#### For each of the genesets answer the below questions:
#### * What is its pvalue, ES, NES and FDR associated with it.
* Mesenchymal:   
p-value: 0.000; ES: 0.86; NES: 2.64; FDR: 0.000;
* Immunoreactive:   
p-value: 0.000; ES: -0.86; NES: -2.96; FDR: 0.000;

#### * How many genes in its leading edge?
* Mesenchymal: 193
* Immunoreactive: 94

#### * What is the top gene associated with this geneset.
* Mesenchymal: FBN1
* Immunoreactive: PROCR

### Notes & Reference
Subramanian et al. (2005). Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles. PNAS. 102(43): 15545-15550.