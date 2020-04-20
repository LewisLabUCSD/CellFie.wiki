GenePattern CellFie Module Tutorial

1.	Data Preparation
Gene expression input data can be provided in .mat or .csv format.

1.1 Providing data in .mat format
For .mat files, you need to provide a Matlab structure variable containing a cell field named "genes" containing the NCBI Entrez gene ID and a double field named "value" containing a matrix with gene expression values for each of your samples (i.e. rows corresponding to genes and columns corresponding to samples). See available example dataTest.mat. 

1.2 Providing data in .csv format
For .csv files, you need to provide an expression matrix with rows corresponding to genes and columns corresponding to samples. The first column is the list of NCBI Entrez gene IDs and the first header row should start with "genes" and be followed by the name of each sample present in your dataset. See available example dataTest.csv.
