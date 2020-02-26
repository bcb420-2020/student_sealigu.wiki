Journal #5 - Homework Assignment: g:profiler Analysis

### Table of Contents
- [Objective](#Objectives)
- [Progress](#Progress)
- [Conclusion](#Conclusion)
- [Notes & Reference](#Notes&Reference)
- Date: Feb. 16th, 2020

### Objectives
1. Use the given list of genes as query and run a g:profiler enrichment analysis.  
2. Answer the following questions.  

### Progress
#### 1. What is the top term returned in each data source?
1. GO:BP GO:0006955 immune response 2.886×10-144
2. GO:CC GO:0098552 side of membrane 2.521×10-33
3. WP WP:WP3945 TYROBP Causal Network 4.799×10-20
4. TF TF:M04788_0 Factor: IRF-1; motif: STTTCACTTTCNNT; match class: 0 3.827×10-21
5. MIRNA MIRNA:hsa-miR-146a-5p hsa-miR-146a-5p 1.012×10-4
6. CORUM CORUM:6418 C1q complex 2.906×10-4
7. HP HP:0001881 Abnormal leukocyte morphology 7.413×10-25

#### 2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)
GO:MF - 1459  
GO:BP - 2286  
GO:CC - 594   
REAC - 2146  
WP - 61  
TF - 553
MIRNA - 199  
CORUM - 3    
HP - 472  

#### 3. How many genes from our query are found in the above genesets?
The query length is 549.
GO:MF - 423  
GO:BP - 423  
GO:CC - 444  
REAC - 323  
WP - 257 
TF - 454
MIRNA - 347  
CORUM - 73    
HP - 112 

#### 4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
Yes, each term is much more specific.

#### 5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?
Immunoreactive.

#### 6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?

### Notes & Reference