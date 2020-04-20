## 1.	Data Preparation
Gene expression matrix can be provided in .mat, .csv, or .xlsx 

     • For **.mat**\* files, you need to provide a structure variable (named e.g. data) containing a cell field named “genes” containing the NCBI Entrez gene ID (one gene by cell) and a double field named “value” containing a matrix with gene expression value for each of the sample you want to evaluate (i.e. with rows corresponding to genes and columns corresponding to samples). See available example [dataTest.mat](https://github.com/LewisLabUCSD/CellFie/blob/master/test/suite/dataTest.mat) 

     • For **.csv**\* or **.xlsx**\* files, you need to provide an expression matrix with rows corresponding to genes and columns corresponding to samples. The first column is the list of genes NCBI Entrez gene ID and the first header row should start with “genes” and be followed by the name of each sample present in your dataset. See available example [dataTest.csv](https://github.com/LewisLabUCSD/CellFie/blob/master/test/suite/dataTest.csv) or [dataTest.xlsx](https://github.com/LewisLabUCSD/CellFie/blob/master/test/suite/dataTest.xlsx) 

     • **Note**\*: The list of genes and associated NCBI Entrez ID present in each reference model can be [downloaded here](https://github.com/LewisLabUCSD/CellFie/raw/master/docs/NCBI_Entrez_gene_ID_models.xlsx) 

## 2.	The CellFie GenePattern Module
Navigate to the [CellFie Module](https://genepattern.org/).  The following steps will walk you through how to set up the analysis.

### 2.1.	Basic Parameters
CellFie requires three user defined inputs:
<img src="https://github.com/LewisLabUCSD/CellFie/blob/master/Images/GenePatternTutorial/GP_image21.png">

- **Data**\* - This is where you upload your gene expression dataset.  If the input data is on your computer, click on **Upload File…**\* and select the .mat or .csv file.  If you are using data hosted online (eg. github), you may provide the URL by clicking on **Add Path or URL…**\* 
- **SampleNumber**\* - This refers to the number of samples present in your data.  The example [dataTest.csv](https://github.com/LewisLabUCSD/CellFie/blob/master/test/suite/dataTest.csv) includes 3 samples.
- **ReferenceModel**\* - Name of the reference model to use to compute metabolic task scores.The drop down menu will prompt you to choose the species specific [genome-scale metabolic model](https://github.com/LewisLabUCSD/CellFie/wiki/List-of-available-genome-scale-models) to be used for the analysis.  The example [dataTest.csv](https://github.com/LewisLabUCSD/CellFie/blob/master/test/suite/dataTest.csv) is a set of data from  a human cell, therefore users would select **Human_recon_2_2**\*.  If you are unsure which model to select, you can check out these lists of [NCBI Entrez IDs] (https://github.com/LewisLabUCSD/CellFie/raw/master/docs/NCBI_Entrez_gene_ID_models.xlsx)  present in each of the reference models to ensure compatibility with your data.

### 2.2.	Advanced Parameters

- **ThreshType**\* - The thresholding type to use (global or local). See section “Threshold definition” for more details. 
- **PercentileOrValue**\* - The type of threshold to use (user-supplied cutoff values or cutoff percentiles). See section “Threshold definition” for more details. 
- **LocalThresholdType**\* - The type of local thresholding (minmaxmean or mean). See section “Threshold definition” for more details. 
- **ThresholdLowerBound**\* - The lower bound to use for thresholding (value or percentile). See section “Threshold definition” for more details. 
- **ThresholdUpperBound**\* - The upper bound to use for thresholding (value or percentile). See section “Threshold definition” for more details. 

## GenePattern Module Outputs
The GenePattern tool provides 5 outputs.

- **Stdout.txt**  - a text file containing the log information of the job submitted
- **taskInfo.csv** - File containing the descriptive information about the 195 tasks assessed
- **score.csv** - File containing the matrix of relative quantifications of the activity of the 195 metabolic tasks (rows) for each sample (columns) of the input data set. Note that if the results present metabolic tasks associated with a negative score, it means that they cannot be calculated either due to the lack of gene expression data or due to the lack of gene information in the reference model used ([download the list](https://doi.org/10.1371/journal.pcbi.1006867.s006) of supported metabolic task for each reference model).
- **score_binary.csv** – File containing the binary version of the metabolic task score matrix.
- **Cellfieout.mat**  - Matlab files containing the information related to the tasks (i.e., taskInfos), and the two score matrices (score and score_binary).