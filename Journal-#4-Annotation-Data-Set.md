Journal #4 Annotation Data Set

### Table of Contents
- [Objective](#Objectives)
- [Progress](#Progress)
- [Conclusion](#Conclusion)
- [Notes & Reference](#Notes&Reference)
- Date: Feb. 8th. 2020

### Objectives
1. Find an annotation data set (excluding GO and Reactome) for human genes.  
2. Find out the various information about this data set.  

### Progress
#### 1. What sort of data is it? What sort of information does it offer us?  
* [KEGG](https://www.genome.jp/kegg/ ) is a database resource for understanding high-level functions and utilities of the biological system, such as the cell, the organism and the ecosystem, from genomic and molecular-level information. It is a computer representation of the biological system, consisting of molecular building blocks of genes and proteins (genomic information) and chemical substances (chemical information) that are integrated with the knowledge on molecular wiring diagrams of interaction, reaction and relation networks (system information)
 
#### 2. When and where was it published? Was it published?  
* Originally published in 1997 [Organizing and computing metabolic pathway data in terms of binary relations](https://www.ncbi.nlm.nih.gov/pubmed/9390290) with countless updates over the years. The lastest, [Toward understanding the origin and evolution of cellular organisms](https://www.ncbi.nlm.nih.gov/pubmed/31441146) published in 2019.

#### 3. Is this annotation set updated regularly or is it a static source?
* KEGG is updated regularly.

#### 4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)  
* You can find the KEGG database directly from the KEGG website and also you can use KEGGREST library in R to access the database.

#### 5. How is the data formatted and released? Does it exist in some sort of standard file format?
* The data is in text format.

#### 6. What identifiers are associated with these annotations?  
* The KEGG object identifier or simply the KEGG identifier (kid) is a unique identifier for each KEGG object, which is also the database entry identifier.  

### Notes & Reference
1. https://risserlin.github.io/BCB420-lectures-public/lecture5_differential_expression.html#95  
2. https://www.genome.jp/kegg/ 