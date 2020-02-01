Journal #3 - Map and Normalization

### Table of Contents
- [Objective](#Objectives)
- [Progress](#Progress)
- [Conclusion](#Conclusion)
- [Notes & Reference](#Notes&Reference)
- Date: Jan. 30, 2020

### Objectives
Develop the R code in the R Notebook.

### Progress
1. Download the data directly from R code not just manually downloaded.
2. Download the data only when necessary, do not re-download the data every time run the R Notebook.
3. Access the data sets after downloading.
4. Learn how to use the GEO2R.
5. Go to the GEO2R in NCBI. Compare two or more groups of samples in order to identify genes that are differentially expressed across experimental conditions.  
6. Map rows to symbols according to the human gene database directly from Bioconductor.
7. For the final result, the row names are the HUGO gene symbol, the column names are the GSM--- reference.
8. The table not only has the values but also have the probe ids and Ensembl ids.
9. Apply the normalization to the values.
10. The values are normalized by log2 already, but learn to normalize the data by myself from lecture slides.
11. Have some plots as outputs.

### Conclusion
1. The most confusing part is the mapping. I have many data that don't have any symbols to map according to the database.
2. The normalization of data influences my output results, the boxplots can show the results inside the R Notebook.

### Notes & Reference
1. https://github.com/bcb420-2020/General_Course_Info/wiki/Assignment%231#Select_an_Expression_Data_Set
2. https://www.ncbi.nlm.nih.gov/geo/info/geo2r.html#how_to_use
3. https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE41816
4. https://risserlin.github.io/BCB420-lectures-public/lecture4_data_exploration_and_normalization.html#1